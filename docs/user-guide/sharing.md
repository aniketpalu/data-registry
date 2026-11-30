# Share registry access

Start with what the recipient needs to do. Registry access, access to a connection Secret, and access to the physical
data are separate decisions. The [authorization guide](auth.md) explains the roles and how to grant, verify, and revoke
them.

| Goal | Supported approach |
| --- | --- |
| Share a project's catalog for reading | Bind `feast-data-registry-viewer` in that project. |
| Let someone manage a project's catalog | Bind `feast-data-registry-admin` in that project. |
| Share just one asset in a project | Use a separate project for that asset; registry roles cannot select one asset. |
| Update only one connection Secret | Ask an administrator about a named-Secret role; registry access is separate. |

## Share one asset, without the others

A registry role applies to every collection and asset in its OpenShift project. To isolate one asset, create a
dedicated project, register the asset there, and grant the recipient a registry-only role in that project. Registering
the asset records metadata; it does not copy the underlying data. Grant storage access separately if the recipient
needs to read the data. Check the recipient's access to both the shared project and the original project.

## Let someone update a connection Secret

An asset can refer to a connection Secret, but registry permissions do not grant Secret access. If the recipient needs
to update an existing Secret, an administrator can create a Kubernetes Role limited to that Secret's name and the
required verbs, such as `get`, `update`, or `patch`. A `get` grant reveals that Secret's values. This does not narrow
their registry access to one asset. Avoid the standard `edit` role when they should not edit other project resources.
[Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources)
explains named-resource limits.

Test the recipient's actual workflow before relying on the narrow Role. The Dashboard's connection editor may need
additional permissions, and `list secrets` can expose the contents of **all Secrets** in the project.
Updating a Secret can also affect other resources that use it. For strict isolation, put the asset and its connection
in a dedicated project or have an administrator update the Secret.

## What if the recipient has `edit`, but not `admin`?

In that project, `edit` directly allows registry reads but not writes. It also allows edits to many other project
resources, including Secrets, but does not allow managing roles or RoleBindings. To allow registry management without
giving general project `admin` access, a project administrator can bind `feast-data-registry-admin`. Grants combine:
an additional registry role does not remove any permission from `edit`. An editor might also use a more privileged
ServiceAccount in the project, so `edit` is not a strict registry write boundary.

For a full exercise with group bindings, Dashboard discovery, and access checks, see the
[Data Registry customer walkthrough][walkthrough].

[walkthrough]: https://github.com/red-hat-data-services/red-hat-ai-examples/tree/main/examples/data-registry
