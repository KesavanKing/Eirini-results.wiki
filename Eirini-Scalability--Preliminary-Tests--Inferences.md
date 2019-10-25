
## **Purpose**

To ensure the scalability of Eirini and Identify the maximum limit of applications that it can deploy concurrently without any issues.

## **Test Environment**

[Eirini Release - v0.21.0](https://github.com/cloudfoundry-incubator/eirini-release/releases/tag/v0.21.0) with OPI Staging enabled

[Gardener](https://gardener.cloud/) provisioned Kubernetes cluster deployed in Google Cloud.

**Worker Pool Specifications:** Initial size with 10 autoscaling enabled till 100. 

**Worker nodes:** Container Linux by CoreOS 2135.6.0 (Rhyolite) Kernel Version: 4.19.56-coreos-r1 Container Runtime: Docker://18.6.3

     helm list  
    NAME    REVISION    UPDATED                     STATUS      CHART         APP VERSION    NAMESPACE  
    scf     1           Thu Oct 24 21:18:06 2019    DEPLOYED    cf-2.16.4     1.4            scf  
    uaa     1           Thu Oct 24 19:49:09 2019    DEPLOYED    uaa-2.18.0    1.5.0          uaa
    
    k get all -n uaa  
    NAME                            READY   STATUS      RESTARTS   AGE  
    pod/mysql-0                     1/1     Running     0          16h  
    pod/mysql-proxy-0               1/1     Running     0          16h  
    pod/secret-generation-1-6jnlg   0/1     Completed   0          16h  
    pod/uaa-0                       1/1     Running     0          16h
    
    NAME                           READY   AGE  
    statefulset.apps/mysql         1/1     16h  
    statefulset.apps/mysql-proxy   1/1     16h  
    statefulset.apps/uaa           1/1     16h
    
    NAME                            COMPLETIONS   DURATION   AGE  
    job.batch/secret-generation-1   1/1           2m13s      16h
    
    k get all -n scf
    NAME                                 DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE  
    daemonset.apps/loggregator-fluentd   50        50        50      50           50          <none>          14h  
      
    NAME                     READY   UP-TO-DATE   AVAILABLE   AGE  
    deployment.apps/bits     1/1     1            1           14h  
    deployment.apps/eirini   1/1     1            1           14h  
      
    NAME                                DESIRED   CURRENT   READY   AGE  
    replicaset.apps/bits-849c78b94c     1         1         1       14h  
    replicaset.apps/eirini-7f46c48f57   1         1         1       14h  
      
    NAME                                   READY   AGE  
    statefulset.apps/adapter               2/2     14h  
    statefulset.apps/api-group             12/12   14h  
    statefulset.apps/blobstore             1/1     14h  
    statefulset.apps/cc-clock              2/2     14h  
    statefulset.apps/cc-uploader           2/2     14h  
    statefulset.apps/cc-worker             2/2     14h  
    statefulset.apps/cf-usb-group          1/1     14h  
    statefulset.apps/doppler               4/4     14h  
    statefulset.apps/locket                2/2     14h  
    statefulset.apps/log-api               2/2     14h  
    statefulset.apps/log-cache-scheduler   2/2     14h  
    statefulset.apps/mysql                 1/1     14h  
    statefulset.apps/nats                  2/2     14h  
    statefulset.apps/nfs-broker            2/2     14h  
    statefulset.apps/router                4/4     14h  
    statefulset.apps/routing-api           2/2     14h  
    statefulset.apps/syslog-scheduler      2/2     14h  
    statefulset.apps/tcp-router            2/2     14h  
      
    NAME                                  COMPLETIONS   DURATION   AGE  
    job.batch/post-deployment-setup-1     1/1           8m40s      14h  
    job.batch/rootfs-patcher-v107.0.0-1   1/1           50s        14h  
    job.batch/secret-generation-1         1/1           112s       14h  
    job.batch/secret-smuggler-1           1/1           2m4s       14h
    
    k version  
    Client Version: [version.Info](http://version.info/){Major:"1", Minor:"12", GitVersion:"v1.12.7", GitCommit:"6f482974b76db3f1e0f5d24605a9d1d38fad9a2b", GitTreeState:"clean", BuildDate:"2019-03-25T02:52:13Z", GoVersion:"go1.10.8", Compiler:"gc", Platform:"darwin/amd64"}  
    Server Version: [version.Info](http://version.info/){Major:"1", Minor:"13", GitVersion:"v1.13.11", GitCommit:"25074a190ef2a07d8b0ed38734f2cb373edfb868", GitTreeState:"clean", BuildDate:"2019-09-18T14:34:46Z", GoVersion:"go1.11.13", Compiler:"gc", Platform:"linux/amd64"}


## **Test Framework Used**

[Diego Stress Tests](https://github.com/cloudfoundry/diego-stress-tests)

## **Test Configurations**

 - Concurrent Push configured  initially with 30 and Reduced further to
   10 due to high startup and Push times.
 - Basic HA configurations for the CF Control plane components and
   scaled the replicas as we go.

## **Inferences**

 -  We are able to push/deploy 2500 applications without any issues. 
 -  Beyond 2500 applications, We tend to see errors from Cloud controller,
     **Staging  error - Error with Blobstore: Execution expired** - [Issue-eirini](https://github.com/cloudfoundry-incubator/eirini-release/issues/118), [Issue-capi](https://github.com/cloudfoundry/capi-release/issues/154)

     `{"timestamp":1571996925.8610494,"message":"Error with blobstore: execution expired","log_level":"error","source":"cc.blobstore.dav_client","data":{"request_guid":"4d38ac7f-f2b9-41e7-5769-48950110992a::6a2eed76-0421-41db-a6e1-0adc0ae73379"},"thread_id":47400707960680,"fiber_id":47400706835640,"process_id":1,"file":"/var/vcap/packages/.src/f35e42dad6bb5485a125f9596c089f03a671a5daacb535f01c5e3069d428de31/cloud_controller_ng/lib/cloud_controller/blobstore/webdav/dav_client.rb","lineno":203,"method":"raise_blobstore_error"}{"timestamp":1571996940.6471615,"message":"Error with blobstore: execution expired","log_level":"error","source":"cc.blobstore.dav_client","data":{"request_guid":"4d38ac7f-f2b9-41e7-5769-48950110992a::6a2eed76-0421-41db-a6e1-0adc0ae73379"},"thread_id":47400707960680,"fiber_id":47400706835640,"process_id":1,"file":"/var/vcap/packages/.src/f35e42dad6bb5485a125f9596c089f03a671a5daacb535f01c5e3069d428de31/cloud_controller_ng/lib/cloud_controller/blobstore/webdav/dav_client.rb","lineno":203,"method":"raise_blobstore_error"}`
     
  - cf-stats unavailable error: Stats server temporarily available
`{"timestamp":1571986999.7881095,"message":"Request failed: 503: {\"errors\"=>[{\"detail\"=>\"Stats unavailable: Stats server temporarily unavailable.\", \"title\"=>\"CF-StatsUnavailable\", \"code\"=>200002, \"test_mode_info\"=>{\"detail\"=>\"Stats unavailable: Stats server temporarily unavailable.\", \"title\"=>\"CF-StatsUnavailable\"}`

 - We could observe the load is unevenly distributed to the dopplers, though we have 4 dopplers deployed, its been processed or handled by only one - [Issue-eirini 114](https://github.com/cloudfoundry-incubator/eirini-release/issues/114) 

 ![DopplerUnevenLoad](https://github.com/KesavanKing/Eirini-results/blob/v1.0/DopplersUnevenLoad.png?raw=true)
 - Further applying workarounds like manual restarts(observed in the below metrics) and scaling of Doppler, api-group pods and restarting blobstore resulted in successful cf push of applications for a short while, but further application deployments resulted with the same errors.Rather at the same time `cf scale <appname> -i <instancecount>` worked perfectly.

![pod sts counts](https://github.com/KesavanKing/Eirini-results/blob/v1.0/PodVs%20Statefulsets.png?raw=true)
## **Average Push, Start, Accessing Route and Delete Times**

During the load tests, We tried to push the sample Dora applications in parallel to observe the CF Push time,  Initial Application starting time, Time taken to access the route of deployed application and Application Deletion Time. 
Below observations are in average ignoring the peaks and in seconds.
![Push Time Metrics](https://github.com/KesavanKing/Eirini-results/blob/v1.0/PushandStartTime.png?raw=true)

## CF Control Plane Metrics

![enter image description here](https://github.com/KesavanKing/Eirini-results/blob/v1.0/EiriniTestsMetrics.png?raw=true)



