# Image pull failures

## Symptoms
- `ImagePullBackOff` alert fires, or `kubectl get pods` shows `ImagePullBackOff` / `ErrImagePull`.
- Pod sits in `Pending` or `ContainerCreating` and never starts. No app logs exist yet, because the container never ran.

## Quick checks
```bash
# the events spell out the exact failure: not found, unauthorized, or timeout
kubectl describe pod <pod> -n <namespace>

# does the tag actually exist in the registry?
# (run from anywhere that can reach it)
docker manifest inspect <registry>/<image>:<tag>

# is the pull secret present in this namespace and named on the pod?
kubectl get secret -n <namespace>
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.imagePullSecrets}'
```

## Common causes, in the order I hit them
1. **Typo or missing tag** - the deploy references a tag CI never pushed, or pushed under a different name. `manifest unknown` in the events. Fix the tag or the push step; do not retag an old image to match, that hides the broken pipeline.
2. **Pull secret missing or stale** - private registry, `unauthorized` / `401` in the events. Secrets are per namespace: a secret that works in `default` does nothing for a pod in another namespace. Recreate it in the right namespace, and check whether the registry rotated the token.
3. **Registry rate limiting** - public registries throttle anonymous and free tier pulls (`toomanyrequests` in the events). Shows up as a fleet wide failure right after a big rollout or node replacement, because every node pulls at once. Pull through a mirror or authenticated account instead of raising retries.
4. **Node cannot reach the registry** - `i/o timeout` or DNS errors in the events, usually on one node or one subnet. Compare with a pod scheduled to a healthy node. Check egress rules and DNS from the node before touching the workload.
5. **Image too big / slow pull on a fresh node** - first pull of a multi GB image on a new node can exceed the alert window. If the events show steady progress and it clears on its own, it is a cold node problem, not an outage. Slimming the image helps more than raising the timeout.

## Notes
- `ErrImagePull` is the first failed attempt; `ImagePullBackOff` is the same failure with the backoff timer running. Same diagnosis either way.
- Do not "fix" this by switching the workload to `imagePullPolicy: Always` or `:latest`. That makes deploys non repeatable and turns the next registry hiccup into an outage.
