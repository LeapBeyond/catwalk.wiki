## A page for workarounds which fix common (and some uncommon) issues.

### Issues related to building and pushing base image

* After running `docker build & push`, error `Get http://localhost:5000/v2/: dial tcp [::1]:5000: connect: connection refused`
* `docker run -d -p 5000:5000 --restart=always --name registry registry:2`
* https://github.com/docker/for-mac/issues/3611#issuecomment-479507361
* `GPG error` during build
* Possible cause 1: image mirror having issues, try updating with `apt-get update`
* Possible cause 2: disk partitioning issues, try `docker system prune` and `docker volume prune` to free up some space. 
* Possible cause 3: docker out-of-date, try updating docker.