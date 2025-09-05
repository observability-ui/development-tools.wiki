In order to pull from [registry.ci.openshift.org](http://registry.ci.openshift.org/), you may be able to follow these steps:
1. log into https://console-openshift-console.apps.ci.l2s4.p1.openshiftapps.com/ using RH internal SSO
1. User dropdown > Copy login command > copy the oc login command from this page
1. In your terminal, paste the login command from :two:
1. Execute the command oc registry login
1. Now you should be able to pull from that registry 
If you have your pull secret for podman set up differently than default, you can use oc registry login --to <path-to-pull-secret> to save your creds to whatever pull secret file you use

Source https://redhat-internal.slack.com/archives/C07UX8H24G7/p1741117000990689?thread_ts=1741052566.684469&cid=C07UX8H24G7