# Step 5 — Optimistic UI: Update the Screen Before the Server Answers

Optimistic UI applies a mutation locally and immediately, then reconciles with the server. It is for high-frequency, low-risk actions where a round-trip is visible. It is not for irreversible, money-moving, or authorization-sensitive actions.

## Good candidates

- Likes, reactions, stars, upvotes.
- Toggles and checkboxes (follow, mute, read/unread, feature toggles).
- Status changes (todo → done, mark read).
- Reordering items (drag-and-drop, list position).
- Small list add/edit/delete where the server assigns no critical fields.
- Optimistic navigation for predictable transitions.

## Keep pessimistic

- Payments, checkout, refunds.
- Destructive deletes that need confirmation.
- Auth/login, permission changes.
- Multi-step forms with server validation.
- Anything where the server may reject for business reasons the user must see first.

## The optimistic contract

Apply the same six steps in every framework:

1. Cancel or ignore in-flight reads for the affected key.
2. Snapshot the previous state.
3. Apply the optimistic update immediately.
4. Send the request.
5. On success, reconcile with the server's canonical value.
6. On failure, roll back to the snapshot and show clear feedback.

Also handle:
- Rapid taps: queue, debounce, or disable while pending.
- Idempotency: send an idempotency key for retryable mutations.
- Ordering: define last-write-wins vs. server-authority when responses arrive out of order.
- Offline: queue or show a clear failure; never leave a phantom state.

## Per-stack patterns

### React Query (v5)
```ts
const qc = useQueryClient();

useMutation({
  mutationFn: (vars: { id: string }) => toggleLike(vars.id),
  onMutate: async (vars) => {
    await qc.cancelQueries({ queryKey: ["post", vars.id] });
    const prev = qc.getQueryData<Post>(["post", vars.id]);
    qc.setQueryData<Post>(["post", vars.id], (old) =>
      old ? { ...old, liked: !old.liked, likes: old.likes + (old.liked ? -1 : 1) } : old,
    );
    return { prev };
  },
  onError: (_err, vars, ctx) => {
    if (ctx?.prev) qc.setQueryData(["post", vars.id], ctx.prev);
    toast.error("Could not update. Try again.");
  },
  onSettled: (_data, _err, vars) => {
    qc.invalidateQueries({ queryKey: ["post", vars.id] });
  },
});
```
- `cancelQueries` prevents a stale refetch from overwriting the optimistic value.
- Return the snapshot as context; restore it in `onError`.
- `invalidateQueries` in `onSettled` reconciles to server truth.

### SWR
```ts
const { data, mutate } = useSWR<Post>(`/api/posts/${id}`, fetcher);

async function like() {
  const optimistic = { ...data!, liked: !data!.liked };
  await mutate(
    async () => {
      const updated = await toggleLike(id);
      return updated; // server canonical
    },
    {
      optimisticData: optimistic,
      rollbackOnError: true,
      revalidate: false,
      populateCache: true,
    },
  );
}
```
- `rollbackOnError` restores the previous value automatically.
- Return the server value from the async mutator to populate the cache.

### Apollo Client
```ts
await client.mutate({
  mutation: TOGGLE_LIKE,
  variables: { id },
  optimisticResponse: {
    toggleLike: { __typename: "Post", id, liked: true, likes: 42 },
  },
  update(cache, { data }) {
    // write the canonical result into the cache
  },
});
```
- Apollo applies the optimistic layer immediately and removes it automatically if the mutation errors.
- Include `__typename` and every field the UI reads, or the cache may merge badly.
- Use `update`/`cache.modify` to reconcile the canonical response.

### RTK Query
```ts
toggleLike: builder.mutation<void, { id: string }>({
  query: ({ id }) => ({ url: `/posts/${id}/like`, method: "POST" }),
  async onQueryStarted({ id }, { dispatch, queryFulfilled }) {
    const patch = dispatch(
      api.util.updateQueryData("getPost", id, (draft) => {
        draft.liked = !draft.liked;
      }),
    );
    try {
      await queryFulfilled;
    } catch {
      patch.undo();
    }
  },
}),
```

### React `useOptimistic`
```tsx
function LikeButton({ post, onLike }: { post: Post; onLike: (id: string) => Promise<void> }) {
  const [optimistic, setOptimistic] = useOptimistic(post, (state, liked: boolean) => ({
    ...state,
    liked,
  }));

  return (
    <button
      onClick={() => startTransition(async () => {
        setOptimistic(!optimistic.liked);
        await onLike(optimistic.id);
      })}
    >
      {optimistic.liked ? "♥" : "♡"}
    </button>
  );
}
```
- `useOptimistic` reverts automatically when the transition's async action throws.
- The update must run inside a transition/action.

### Vue Query / Svelte Query
```ts
// Vue Query mirrors React Query
const m = useMutation({
  mutationFn: toggleLike,
  onMutate: async (id) => {
    await queryClient.cancelQueries({ queryKey: ["post", id] });
    const prev = queryClient.getQueryData(["post", id]);
    queryClient.setQueryData(["post", id], (o: Post) => ({ ...o, liked: !o.liked }));
    return { prev };
  },
  onError: (_e, id, ctx) => queryClient.setQueryData(["post", id], ctx!.prev),
  onSettled: (_d, _e, id) => queryClient.invalidateQueries({ queryKey: ["post", id] }),
});
```

### Manual (useState / Zustand / Redux)
```ts
async function toggle() {
  const prev = state;
  setState({ ...state, liked: !state.liked }); // optimistic
  try {
    const updated = await api.toggleLike(state.id);
    setState(updated); // reconcile
  } catch {
    setState(prev); // rollback
    notifyError();
  }
}
```
- Snapshot, apply, reconcile, roll back. The same contract without a library.

## Verify

- Inject a failing request: the UI rolls back and shows feedback.
- Rapid clicks: no duplicate mutations, no stuck pending state, final state matches the server.
- Success: the optimistic value is replaced by the canonical server value.
- Out-of-order responses: the final state is consistent with the chosen policy.
- Refresh after the action: the server agrees with what the UI showed.
- Offline: a clear failure or queued retry, never a silent phantom state.

## Pitfalls

- Forgetting to snapshot, so failure cannot roll back.
- Not cancelling in-flight reads, so a refetch overwrites the optimistic update.
- Optimistic updates for actions the server may reject for reasons the user must see.
- Missing pending state, allowing double submits.
- Replacing the whole object and dropping fields the server returns.
- Assuming success and never reconciling, leaving the UI permanently out of sync.
- Using optimistic UI for destructive or financial actions.
