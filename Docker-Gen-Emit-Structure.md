The emitted structure consists of the following Go structs:

```go
type RuntimeContainer struct {
	ID        string
	Addresses []Address
	Gateway   string
	Name      string
	Image     DockerImage
	Env       map[string]string
	Volumes   map[string]Volume
}

type Address struct {
	IP       string
	Port     string
	HostPort string
	Proto    string
}

type DockerImage struct {
	Registry   string
	Repository string
	Tag        string
}

type Volume struct {
	Path      string
	HostPath  string
	ReadWrite bool
}
```

For example, this is a JSON version of an emitted RuntimeContainer struct:

```json
{
   "ID":"71e9768075836eb38557adcfc71a207386a0c597dbeda240cf905df79b18cebf",
   "Addresses":[
      {
         "IP":"172.17.0.4",
         "Port":"22"
      }
   ],
   "Gateway":"172.17.42.1",
   "Name":"docker_register",
   "Image":{
      "Registry":"jwilder",
      "Repository":"docker-register"
   },
   "Env":{
      "ETCD_HOST":"172.17.42.1:4001",
      "PATH":"/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
      "DOCKER_HOST":"unix:///var/run/docker.sock",
      "HOST_IP":"172.17.42.1"
   },
   "Volumes":{
      "/mnt":{
         "Path":"/mnt",
         "HostPath":"/Users/joebob/tmp",
         "ReadWrite":true
      }
   }
}
```

Refer to http://golang.org/pkg/text/template/ for how to access this data in your .tmpl file.