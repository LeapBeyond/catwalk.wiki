## This is the "for dummies" page to go through catwalk, one step at a time. 

* [Quick start](https://github.com/LeapBeyond/catwalk/wiki/Quick-start)
* Tutorials:
    * [How to wrap an sklearn model](https://github.com/LeapBeyond/catwalk/tree/master/tutorials/sklearn)
    * [How to build and deploy model server images](https://github.com/LeapBeyond/catwalk/wiki/How-to-build-and-deploy-model-server-images)

### Planned contents are:
* Tutorial on how to import catwalk into a python project & Python API usage eg loading models
* deployment to cloud services eg AWS via docker
* Troubleshooting

### Troubleshooting
* GPG error
** it could be caused by mirror having issues, try updating with `apt-get update`; if that doesn't work, it could be due to disk partitioning issues, try `docker system prune` and `docker volume prune` to free up some space. If that still doesn't work, try updating docker.  