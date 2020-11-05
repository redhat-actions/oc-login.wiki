### Table of Contents

- [Background](#background)
- [Creating the ServiceAccount](#creating-the-serviceaccount)
- [Configuring the ServiceAccount](#configuring-the-serviceaccount)
- [Deleting the ServiceAccount](#deleting-the-serviceaccount)

## Background

When logging in to a Kubernetes cluster from an automated environment, it is recommended to use a functional ServiceAccount rather than personal credentials.

The advantages of this approach are:
- ServiceAccount tokens do not expire.
    - See [Why do I keep having to login from the command line?](https://cookbook.openshift.org/accessing-an-openshift-cluster/why-do-i-keep-having-to-login-from-the-command-line.html)
- Developers working on workflow automation do not have to worry about securing personal credentials.
- ServiceAccount tokens can be trivially revoked without disrupting a specific user.

The disadvantage of this approach is that it requires elevated permissions in order to grant the ServiceAccount the roles it needs.

## Creating the ServiceAccount
Also see [How can I create a Service Account for Scripted Access?](https://cookbook.openshift.org/accessing-an-openshift-cluster/how-can-i-create-a-service-account-for-scripted-access.html).

```bash
# First, name your ServiceAccount (the Kubernetes shortname is "sa")
export SA=github-action-sa
# and create it.
oc create sa $SA

# Now, we have to find the `name` of the secret in which the ServiceAccount's apiserver token is stored.
# The apiserver token is the first secret. The second secret is for the cluster's container registry.
export SECRET_NAME=$(oc get sa $SA -o jsonpath='{.secrets[0].name}{"\n"}')

# Finally, get the token from the secret.
oc get secret $SECRET_NAME -o jsonpath='{.data.token}{"\n"}';

```

## Configuring the ServiceAccount

Now, you have to give your ServiceAccount permissions to make changes to your cluster. By default, it has no permissions.

You will need permission to edit rolebindings in your namespace in order to edit the ServiceSccount's permissions.
If you receive permissions errors when running `oc policy` commands, ask your cluster administrator for help.

Refer to [Understanding and Creating Service Accounts](https://docs.openshift.com/container-platform/4.6/authentication/understanding-and-creating-service-accounts.html#service-accounts-granting-roles_understanding-service-accounts).

For example, to allow your ServiceAccount to apply a manifest:
```bash
oc policy add-role-to-user edit -z $SA
```

Now you can use the ServiceAccount in your workflows.

## Deleting the ServiceAccount

If you want to revoke the serviceaccount's access, simply delete it.
```bash
oc delete sa $SA
```
