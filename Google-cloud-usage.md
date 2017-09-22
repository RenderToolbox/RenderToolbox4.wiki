## Overview
The rtbBatchRenderer and related commands are configured to call a docker container (pbrt-v2-spectral).  The container  is stored on dockerHub and we normally download it either locally or to a bucket on Google Cloud. Depending on how you set up "hints" slots (see below) the container will be executed either locally or on the Google Cloud.  This page describes how to configure your script and computer to execute on Google Cloud.

## Gcloud command line tools 
This section describes what you need to install on your computer to use gcloud.  There is a separate page for how you set up your account to use the Alibaba Cloud (aliyun) servces.

Download and install the command line tools [gcloud and gsutil](https://cloud.google.com/storage/docs/gsutil_install). Then, using gcloud, install

    gcloud components install kubectl

(BW note) I have not yet set up the port and am getting a port 8080 error.  I am reading [these issues pages](https://github.com/kubernetes/kubernetes/issues/23726).


At Stanford, HB set up a google cloud (gcloud) project that we use for running the docker container (pbrt-v2-spectral).  These notes describe the general installation of gcloud (and with it kubernetes).

Download [gcloud, gsutil, kubectl here](https://cloud.google.com/sdk/)

There are a few places you must adjust to use the google cloud.

```
hints.batchRenderStrategy.renderer = RtbPBRTCloudRenderer(hints);  % NOT SURE ABOUT ORDERING BUT THIS WORKS
hints.batchRenderStrategy.renderer.pbrt.dockerImage = 'gcr.io/primal-surfer-140120/pbrt-v2-spectral-gcloud';
hints.batchRenderStrategy.renderer.cloudFolder = ...
    fullfile('gs://primal-surfer-140120.appspot.com',hints.recipeName);

%% Initialize for kubernetes on google cloud
rtbCloudInit(hints);
```
We also need to specify a JSON file that serves as a token giving you permission to access the system.

    % Path to a storage admin access key in HB's case.  You will have to
    hints.tokenPath = fullfile('JSON TOKEN FILE FOR YOU');

To generate your very own JSON token file, it may be possible to use the [service account](https://cloud.google.com/iam/docs/creating-managing-service-accounts#creating_a_service_account)

```
gcloud iam service-accounts create my-sa-123 --display-name "my service account"
gcloud iam service-accounts list
```

The straightforward way is to go to your cloud.google.com login, 

* choose from the left IAM and admin services
* service account
* create service account
* use a name like storage-admin-username
* Pick the role Storage -> Storage admin
* Check furnish new private key (select JSON)

Notice that HB had to create a special docker container that wraps around the pbrt-v2-spectral and can be run on the google cloud.  The reason is that on google cloud you have to download the data from the server (which is the cloudFolder) and then return the data.  The gcloud container takes care of moving the data from the cloud bucket and then return the data there.

HB set the cloud branch up so that we can run multiple docker containers at once on an elastic cloud implementation, and then we harvest the results.  This all runs from grey (which has gcloud installed).  You can sign in to gcloud with your google login.  Then run gcloud init.  The process looked like this

```
gcloud init
Welcome! This command will take you through the configuration of gcloud.

Your current configuration has been set to: [default]

You can skip diagnostics next time by using the following flag:
  gcloud init --skip-diagnostics

Network diagnostic detects and fixes local network connection issues.
Checking network connection...done.                                              
Reachability Check passed.
Network diagnostic (1/1 checks) passed.

You must log in to continue. Would you like to log in (Y/n)?  Y

Your browser has been opened to visit:

    https://XXXX-VERY LONG --- XXX

[90209:90243:0807/154855.970886:ERROR:browser_gpu_channel_host_factory.cc(103)] Failed to launch GPU process.
Created new window in existing browser session.

Created new window in existing browser session.
You are logged in as: [bwandell@gmail.com].

Pick cloud project to use: 
 [1] primal-surfer-140120
 [2] Create a new project
Please enter numeric choice or text value (must exactly match list 
item):  1

Your current project has been set to: [primal-surfer-140120].

Your project default Compute Engine zone has been set to [us-west1-b].
You can change it by running [gcloud config set compute/zone NAME].

Your project default Compute Engine region has been set to [us-west1].
You can change it by running [gcloud config set compute/region NAME].

Created a default .boto configuration file at [/home/wandell/.boto]. See this file and
[https://cloud.google.com/storage/docs/gsutil/commands/config] for more
information about configuring Google Cloud Storage.
Your Google Cloud SDK is configured and ready to use!

* Commands that require authentication will use bwandell@gmail.com by default
* Commands will reference project `primal-surfer-140120` by default
* Compute Engine commands will use region `us-west1` by default
* Compute Engine commands will use zone `us-west1-b` by default

Run `gcloud help config` to learn how to change individual settings

This gcloud configuration is called [default]. You can create additional configurations if you work with multiple accounts and/or projects.
Run `gcloud topic configurations` to learn more.

### kubectl

To install kubernetes, see [this page](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

You can use a curl command, or 

    gcloud components install kubectl

or 

    brew install kubectl

Useful commands include finding the status of your running jobs

    kubectl get jobs --all-namespaces
    
### Some things to try next:

* Run `gcloud --help` to see the Cloud Platform services you can interact with. And run `gcloud help COMMAND` to get help on any gcloud command.
* Run `gcloud topic -h` to learn about advanced features of the SDK like arg files and output formatting
```


