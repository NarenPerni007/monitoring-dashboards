# Container OOMKilled

## Symptoms
- `ContainerOOMKilled` alert fires, or `kubectl get pods` shows a container restarting with reason `OOMKilled`.
- `kubectl describe pod` shows `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`.
- The pod often looks healthy between restarts, which is why this gets missed until the restart count climbs.

Exit code 137 on its own is not proof. It just means SIGKILL. The `OOMKilled` reason in the container status is the part that confirms the kernel or cgroup OOM killer did it.

## Quick checks
```bash
# confirm it was OOM and not a kill from somewhere else
kubectl describe pod <pod> -n <namespace> | grep -A5 "Last State"

# what did it print before it died
kubectl logs <pod> -n <namespace> --previous

# usage right now vs the limit in the spec
kubectl top pod <pod> -n <namespace> --containers
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.containers[*].resources}'; echo

# is the whole node under memory pressure, or just this container
kubectl describe node <node> | grep -A3 Pressure
kubectl top node <node>
```

## Decide which problem you have

1. **Container limit too low, node is fine** - usage sits right at the limit and the node has memory free. The app is doing normal work, it just outgrew the limit it was given. Raise `resources.limits.memory` and the request with it, then watch usage for a day before calling it done.
2. **Usage climbs steadily until it dies** - restarts on a fairly regular cycle, memory graph is a sawtooth that never levels off. That is a leak or an unbounded cache/queue in the app. Raising the limit only buys time. Get a heap profile or at least `--previous` logs and open a bug against the app.
3. **Node under pressure, several pods dying** - not an app problem. Check for one pod with no limits eating the node, or a node that is simply too small for what got scheduled onto it. See the node `HighMemoryUsage` alert notes in the README.
4. **Runtime heap set higher than the container limit** - common with JVM services. If `-Xmx` plus metaspace, thread stacks and direct buffers add up to more than the cgroup limit, the JVM thinks it has room it does not have. Keep max heap at roughly 70 percent of the container limit and leave the rest for off-heap.

## Fixes
- Sized too small: bump limit and request together. Raising only the limit leaves the scheduler placing the pod as if it were small, so node pressure comes back.
- Leaking: roll back if it started with a deploy (`kubectl rollout undo deploy/<name> -n <namespace>`), otherwise restart buys a clean heap while the fix is worked on.
- One noisy pod: set limits on the offender before adding nodes. Capacity added under an unlimited pod disappears fast.

## Do not
- Do not just delete the pod. It comes back with the same limit and dies again.
- Do not remove the memory limit to stop the alert. An unlimited container turns a single pod problem into a node problem, and the kernel picks the victim, not you.
