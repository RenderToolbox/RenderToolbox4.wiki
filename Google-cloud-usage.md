We are starting to make tools that integrate google cloud (gcloud) computations with RenderToolbox4.  This includes utilities for interacting with the storage and compute, and utilities for using kubernetes to manage processes.

So far, downloading and [installation gcloud function gsutil](https://cloud.google.com/storage/docs/gsutil_install)  was easy from the main webpage.  (I am running version 4.27 on Mac OSX).

Then installing kubernetes from that using 

    gcloud components install kubectl

But I have not yet set up the port and am getting a port 8080 error.  I am reading [these issues pages](https://github.com/kubernetes/kubernetes/issues/23726).


