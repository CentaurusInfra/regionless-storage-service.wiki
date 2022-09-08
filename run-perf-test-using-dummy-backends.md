Running perf tests in scale involves a lot of backend storages. Sometimes, we could run a "simulated" perf test by NOT engaging the massive amount of backends, instead leveraging the dummy backends.

This doc depicts the steps to run simulated perf, and keeps a record of comparison of data captured from "real" vs "simulated" perf tests.

To run a simulated perf test is quite simple - config.json is the only file that needs change, like below (the ArtificialLatencyInMs being 28 was set based on the "real" test report of 31ms with educated guess of 3ms deduction)
```json
{
  "ConsistentHash": "rendezvous",
  "BucketSize": 10,
  "LocalReplicaNum": 2,
  "RemoteReplicaNum": 1,
  "StoreType": "dummy+latency",
  "Concurrent": true,
  "HashingManagerType": "syncAsync",
  "PipingType": "localSyncRemoteAsync",
  "RemoteStoreLatencyThresholdInMilliSec": 50,
  "Stores": [
    {
      "Region": "us-west-1",
      "AvailabilityZone": "us-west-1b",
      "Name": "hwc-rkv-perf-0908-02-rkv-lab-si-0",
      "Host": "18.144.69.184",
      "Port": 6666,
      "ArtificialLatencyInMs": 1
    },
    {
      "Region": "us-west-2",
      "AvailabilityZone": "us-west-2a",
      "Name": "hwc-rkv-perf-0908-02-rkv-lab-si-1",
      "Host": "34.215.90.213",
      "Port": 6666,
      "ArtificialLatencyInMs": 28
    },
    {
      "Region": "us-east-1",
      "AvailabilityZone": "us-east-1a",
      "Name": "hwc-rkv-perf-0908-02-rkv-lab-si-6",
      "Host": "54.175.179.156",
      "Port": 6666,
      "ArtificialLatencyInMs": 71
    }
  ]
}
``` 

## perf metric comparison
The "real" per test had report as below
```text
$ ./bin/go-ycsb load rkv -P workloads/workloadb
***************** properties *****************
"workload"="core"
"readallfields"="true"
"threadcount"="4"
"scanproportion"="0"
"dotransactions"="false"
"recordcount"="10000"
"updateproportion"="0.05"
"readproportion"="0.95"
"insertproportion"="0"
"requestdistribution"="uniform"
"operationcount"="10000"
**********************************************
INSERT - Takes(s): 10.0, Count: 1263, OPS: 126.8, Avg(us): 31587, Min(us): 3146, Max(us): 64415, 99th(us): 50719, 99.9th(us): 59295, 99.99th(us): 64415
INSERT - Takes(s): 20.0, Count: 2555, OPS: 128.0, Avg(us): 31251, Min(us): 3146, Max(us): 67071, 99th(us): 52671, 99.9th(us): 64415, 99.99th(us): 67071
INSERT - Takes(s): 30.0, Count: 3778, OPS: 126.1, Avg(us): 31649, Min(us): 3146, Max(us): 64607, 99th(us): 51871, 99.9th(us): 59295, 99.99th(us): 64607
INSERT - Takes(s): 40.0, Count: 5174, OPS: 129.5, Avg(us): 30831, Min(us): 3146, Max(us): 64607, 99th(us): 52575, 99.9th(us): 59743, 99.99th(us): 64415
INSERT - Takes(s): 50.0, Count: 6485, OPS: 129.8, Avg(us): 30773, Min(us): 3146, Max(us): 64607, 99th(us): 52031, 99.9th(us): 59487, 99.99th(us): 64415
INSERT - Takes(s): 60.0, Count: 7719, OPS: 128.7, Avg(us): 31022, Min(us): 3146, Max(us): 64415, 99th(us): 52031, 99.9th(us): 58655, 99.99th(us): 63007
INSERT - Takes(s): 70.0, Count: 9022, OPS: 129.0, Avg(us): 30963, Min(us): 3146, Max(us): 64415, 99th(us): 51999, 99.9th(us): 58687, 99.99th(us): 63007
Run finished, takes 1m19.358264319s
INSERT - Takes(s): 79.3, Count: 9997, OPS: 126.0, Avg(us): 31245, Min(us): 3146, Max(us): 64607, 99th(us): 52063, 99.9th(us): 59743, 99.99th(us): 64415

~/work/go-ycsb$ ./bin/go-ycsb run rkv -P workloads/workloadb
***************** properties *****************
"operationcount"="10000"
"readproportion"="0.95"
"requestdistribution"="uniform"
"recordcount"="10000"
"updateproportion"="0.05"
"dotransactions"="true"
"threadcount"="4"
"scanproportion"="0"
"insertproportion"="0"
"readallfields"="true"
"workload"="core"
**********************************************
READ   - Takes(s): 10.0, Count: 6199, OPS: 620.1, Avg(us): 4599, Min(us): 2166, Max(us): 35487, 99th(us): 17071, 99.9th(us): 26143, 99.99th(us): 33759
UPDATE - Takes(s): 10.0, Count: 334, OPS: 33.5, Avg(us): 33915, Min(us): 3342, Max(us): 62399, 99th(us): 53503, 99.9th(us): 62399, 99.99th(us): 62399
Run finished, takes 15.645667596s
READ   - Takes(s): 15.6, Count: 9488, OPS: 606.6, Avg(us): 4724, Min(us): 2166, Max(us): 35487, 99th(us): 17503, 99.9th(us): 26431, 99.99th(us): 33759
UPDATE - Takes(s): 15.6, Count: 512, OPS: 32.8, Avg(us): 32533, Min(us): 3314, Max(us): 65855, 99th(us): 55039, 99.9th(us): 62399, 99.99th(us): 65855
```

The "simulated" per result was like below:
```text
$ ./bin/go-ycsb load rkv -P workloads/workloadb

***************** properties *****************
"readproportion"="0.95"
"readallfields"="true"
"recordcount"="10000"
"scanproportion"="0"
"workload"="core"
"operationcount"="10000"
"dotransactions"="false"
"updateproportion"="0.05"
"threadcount"="4"
"requestdistribution"="uniform"
"insertproportion"="0"
**********************************************
INSERT - Takes(s): 10.0, Count: 1283, OPS: 128.7, Avg(us): 30962, Min(us): 29536, Max(us): 38911, 99th(us): 37535, 99.9th(us): 38847, 99.99th(us): 38911
INSERT - Takes(s): 20.0, Count: 2564, OPS: 128.4, Avg(us): 30979, Min(us): 29536, Max(us): 38431, 99th(us): 36863, 99.9th(us): 38239, 99.99th(us): 38431
INSERT - Takes(s): 30.0, Count: 3839, OPS: 128.1, Avg(us): 31033, Min(us): 29536, Max(us): 38559, 99th(us): 37471, 99.9th(us): 38495, 99.99th(us): 38559
INSERT - Takes(s): 40.0, Count: 5124, OPS: 128.2, Avg(us): 30997, Min(us): 29536, Max(us): 39039, 99th(us): 37471, 99.9th(us): 38847, 99.99th(us): 39007
INSERT - Takes(s): 50.0, Count: 6414, OPS: 128.4, Avg(us): 30972, Min(us): 29536, Max(us): 39455, 99th(us): 37375, 99.9th(us): 39007, 99.99th(us): 39295
INSERT - Takes(s): 60.0, Count: 7706, OPS: 128.5, Avg(us): 30937, Min(us): 29536, Max(us): 39871, 99th(us): 37375, 99.9th(us): 39455, 99.99th(us): 39743
INSERT - Takes(s): 70.0, Count: 9000, OPS: 128.6, Avg(us): 30915, Min(us): 29536, Max(us): 39711, 99th(us): 37375, 99.9th(us): 39263, 99.99th(us): 39711
Run finished, takes 1m17.586525368s
INSERT - Takes(s): 77.6, Count: 9968, OPS: 128.5, Avg(us): 30937, Min(us): 29536, Max(us): 40351, 99th(us): 37471, 99.9th(us): 39903, 99.99th(us): 40351

~/work/go-ycsb$ ./bin/go-ycsb run rkv -P workloads/workloadb
***************** properties *****************
"threadcount"="4"
"workload"="core"
"readproportion"="0.95"
"updateproportion"="0.05"
"requestdistribution"="uniform"
"dotransactions"="true"
"recordcount"="10000"
"insertproportion"="0"
"readallfields"="true"
"operationcount"="10000"
"scanproportion"="0"
**********************************************
READ   - Takes(s): 10.0, Count: 6078, OPS: 607.9, Avg(us): 4894, Min(us): 1970, Max(us): 1029631, 99th(us): 27951, 99.9th(us): 40319, 99.99th(us): 1006079
UPDATE - Takes(s): 10.0, Count: 289, OPS: 29.0, Avg(us): 31633, Min(us): 29200, Max(us): 60063, 99th(us): 52639, 99.9th(us): 60063, 99.99th(us): 60063
Run finished, takes 14.692504697s
READ   - Takes(s): 14.7, Count: 9519, OPS: 648.0, Avg(us): 4155, Min(us): 1970, Max(us): 1006079, 99th(us): 23807, 99.9th(us): 37759, 99.99th(us): 49183
UPDATE - Takes(s): 14.7, Count: 478, OPS: 32.6, Avg(us): 31280, Min(us): 29200, Max(us): 60063, 99th(us): 47103, 99.9th(us): 60063, 99.99th(us): 60063
ubuntu@ip-172-31-30-246:~/work/go-ycsb$ 
```
