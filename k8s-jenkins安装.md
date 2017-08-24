Welcome to the k8s-jenkins wiki!

1. create namespace  
kubectl create namespace
2. create service account  
> #sa.yaml:  
> apiVersion: v1  
> kind: ServiceAccount  
> metadata:  
>   name: sa-jenkins
 
`kubectl create -f sa.yaml`  
`kubectl create clusterrolebinding jenkins --clusterrole cluster-admin --serviceaccount=jenkins:sa-jenkins`  

3. create jenkins  
> #jenkins.yaml:  
> apiVersion: extensions/v1beta1
> kind: Deployment
> metadata:
>   name: jenkins
>   namespace: jenkins
> spec:
>   replicas: 1
>   template:
>     metadata:
>       labels:
>         app: master
>     spec:
>       serviceAccount: sa-jenkins
>       containers:
>       - name: master
>         image: jenkinsci/jenkins:lts
>         ports:
>         - containerPort: 8080
>         - containerPort: 50000
>         volumeMounts:
>         - mountPath: /var/jenkins_home
>           name: jenkins-home
>         resources:
>           limits:
>             cpu: 500m
>             memory: 1500Mi
>           requests:
>             cpu: 500m
>             memory: 1500Mi
>       volumes:
>       - name: jenkins-home
>         nfs:
>           server: 10.93.71.9 
>           path: "/usr1/nfs/k8s/jenkins/home"
> #[END jenkins_deployment]

`kubectl create -f jenkins.yaml  `  

4. create service  
> #service_jenkins.yaml:
> #[START jenkins_service_ui]
>   kind: Service
>   apiVersion: v1
>   metadata:
>     name: jenkins
>     namespace: jenkins
>   spec:
>     type: NodePort
>     selector:
>       app: master
>     ports:
>       - protocol: TCP
>         port: 8080
>         targetPort: 8080
>         name: web
>       - protocol: TCP
>         port: 50000
>         targetPort: 50000
>         name: slaves 
> #[END jenkins_service_ui]  
`kubectl create -f service_jenkins.yaml `  
5. kubernetes 配置  
jenkins url配置: `jenkins service cluster ip:8080  `  
kubernetes namespace 配置: `jenkins  `  
credentials 配置: `sa-jenkins （kubernetes service account） `