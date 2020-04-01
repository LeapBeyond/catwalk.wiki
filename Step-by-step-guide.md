## This is the "for dummies" page to go through catwalk, one step at a time. 

### Planned contents are:
* quick start - explained
* Link to sklearn notebook once it is completed
* Tutorial on how to build docker image
* Tutorial on how to import catwalk into a python project
* Python API usage eg loading models
* deployment to cloud services eg AWS via docker
* Troubleshooting

### Troubleshooting
* GPG error
** it could be caused by mirror having issues, try updating with `apt-get update`; if that doesn't work, it could be due to disk partitioning issues, try `docker system prune` and `docker volume prune` to free up some space. If that still doesn't work, try updating docker.  