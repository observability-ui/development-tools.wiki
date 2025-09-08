### Deploy Changes from /rhobs/observability-operator
```
make operator-image bundle-image operator-push bundle-push  \
    IMAGE_BASE="quay.io/rh-ee-pyurkovi/observability-operator" \
    VERSION=1.0.0-dev-0.1.141
```
```
operator-sdk run bundle \
    quay.io/rh-ee-pyurkovi/observability-operator-bundle:0.5.0-dev-0.1.141 \
    --install-mode AllNamespaces \
    --namespace openshift-operators \
    --security-context-config restricted
```
If you need to redeploy you can run this to clean up the currently installed operator
```
operator-sdk cleanup observability-operator -n openshift-operators
```
[1] https://redhat-internal.slack.com/archives/C07RV4GPQSV/p1736474283153719?thread_ts=1736466932.269569&cid=C07RV4GPQSV
[2] https://docs.google.com/document/d/1d4B9yTVZtapLRYY1plfkAkzjsKHs4YjO5motOIlq4sA/edit?tab=t.0#heading=h.984028ixpzm9

