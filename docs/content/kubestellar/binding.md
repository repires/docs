# Binding workload with WEC

This document is about associating WECs with workload objects. The
primary concept is sometimes called "downsync", which confusingly
refers to both the propagation and [transformation](/docs/user-guide/usage/kubestellar-api/transforming-desired-state)
of desired state from core to WECs _and_ the propagation and
summarization of reported state from WECs to core.

## Binding Basics

The user controls downsync primarily through API objects of kinds
`BindingPolicy` and `Binding`. These go in a WDS and associate
workload objects in that WDS with WECs, along with adding some
modulations on how downsync is done.

`BindingPolicy` is a higher level concept than `Binding`. KubeStellar
has a controller that translates each `BindingPolicy` to a
`Binding`. A user _could_ eschew the `BindingPolicy` and directly
maintain a `Binding` object or let a different controller maintain the
`Binding` object. The `Binding` object
shows which workload objects and which WECs matched the predicates in
the `BindingPolicy` and so is also useful as feedback to the user
about that.

## BindingPolicy

The `spec` of a `BindingPolicy` has two predicates that (1) identify a
subset of the WECs in the inventory of the ITS associated with the WDS
and (2) identify a subset of the workload objects in the WDS. The
primary function of the `BindingPolicy` is to assert the desired
association between (1) and (2). A `BindingPolicy` can also add some
modulations on how those workload objects are downsynced to/from those
WECs.

The WEC-selecting predicate is an array of label selectors in
`spec.clusterSelectors`. These label selectors test the labels of the
inventory objects describing the WECs. The bound WECs are the ones
whose inventory object passes at least one of the label selectors
in `spec.clusterSelectors`.

The workload object selection predicate is in `spec.downsync`, which
holds a list of `DownsyncPolicyClause`s; each includes both a workload
object selection predicate and also three kinds of information that
modulate the downsync. Note that each such clause must have at least
one field specifying part of the workload selection predicate.

For more definitional details about a `BindingPolicy`, see [the API reference](https://pkg.go.dev/github.com/kubestellar/kubestellar@v0.30.0/api/control/v1alpha1#BindingPolicy){# readers of the unrendered sources should see [the Go source](https://github.com/kubestellar/kubestellar/blob/main/api/control/v1alpha1/types.go) instead #}.

Following is an example of a `BindingPolicy` object, used in the
end-to-end test of `createOnly` functionality.

```yaml
apiVersion: control.kubestellar.io/v1alpha1
kind: BindingPolicy
metadata:
  name: nginx
spec:
  clusterSelectors:
  - matchLabels:
      location-group: edge
  downsync:
  - objectSelectors:
    - matchLabels:
        app.kubernetes.io/name: nginx
    resources:
    - namespaces
  - createOnly: true
    objectSelectors:
    - matchLabels:
        app.kubernetes.io/name: nginx
    resources:
    - deployments
```

## Create-Only Workload Objects

Some workload objects are written by a controller that runs on the
WEC, not only by KubeStellar. A Job is an example: a controller on
the WEC creates the Job, and the WDS copy is the source of the
desired state. Without create-only marking, KubeStellar keeps
applying the WDS copy to the WEC. The WEC controller and
KubeStellar then write the same `.spec` fields, and each side keeps
overwriting the other. For a Job this can also fail outright: the
WEC Job may be created with a `.spec.selector` that differs from
the WDS copy, and an update that tries to change a Job selector is
rejected.

Set `createOnly: true` in a `spec.downsync` clause of a
`BindingPolicy` (or in `spec.downsync` of a `Binding` written
directly) to change that behavior for the objects the clause
selects:

- If the object does not exist on the WEC, KubeStellar creates it
  there with the desired state from the WDS.
- If the object already exists on the WEC, KubeStellar does not
  update it. Changes made on the WEC stay in place.
- If the object no longer matches the binding, KubeStellar deletes
  it from the WEC as usual. `createOnly` does not protect an object
  from deletion.

### Several clauses and several bindings

If several `spec.downsync` clauses of one `BindingPolicy` select
the same object, the object is create-only when at least one of
those clauses sets `createOnly: true`. A clause that sets
`createOnly: false` (or leaves it unset) does not cancel a `true`
from another clause.

The rule is per `Binding`. A create-only `Binding` writes the
object at most once, but a different `Binding` that downsyncs the
same object with `createOnly: false` keeps maintaining the desired
state on the WEC and can still fight a WEC controller. To give the
WEC controller sole ownership of the object's `.spec`, make every
`Binding` that downsyncs the object create-only.

### Limits

- Status collection is unchanged. KubeStellar still collects
  reported state (`.status`) from the WEC, so a WEC controller that
  also writes `.status` fields can still conflict with status
  collection. `createOnly` only stops updates to the object.
- If the same object is downsynced by two `Binding`s and either or
  both are create-only, the combined effect is not fully
  understood yet. Test that setup in your own cluster before you
  rely on it.
- A workload that is split across several wrapped objects can be
  deleted and recreated when membership of the wrapped objects
  changes. Such a recreate defeats create-only marking for that
  object.

## Binding

A `Binding` object is the lower-level representation that results from resolving a `BindingPolicy`. It records the concrete set of workload objects and the concrete set of WECs that matched the policy's predicates. The `Binding` is maintained by the KubeStellar controller and serves as both the input to the transport layer and as feedback to the user about what matched.

For the full `Binding` type definition, see [the API reference](https://pkg.go.dev/github.com/kubestellar/kubestellar@v0.30.0/api/control/v1alpha1#Binding).
