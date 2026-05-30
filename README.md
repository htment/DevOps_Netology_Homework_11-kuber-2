# Задание 1. Создать Pod с именем hello-world
Создать манифест (yaml-конфигурацию) Pod.
Использовать image - gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
Подключиться локально к Pod с помощью kubectl port-forward и вывести значение (curl или в браузере).
# Задание 2. Создать Service и подключить его к Pod
Создать Pod с именем netology-web.
Использовать image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
Создать Service с именем netology-svc и подключить к netology-web.
Подключиться локально к Service с помощью kubectl port-forward и вывести значение (curl или в браузере).


# Создадим манифест 

```
apiVersion: v1
kind: Service
metadata:
  name: netology-web-hello-world-nginx-service
spec:
  selector:
    app.kubernetes.io/name: proxy
  ports:
  - name: name-of-service-port
    protocol: TCP
    port: 8000
    targetPort: 8080

---
apiVersion: v1
kind: Pod
metadata:
  name: hello-world-nginx
  labels:
    app.kubernetes.io/name: proxy
spec:
  containers:
  - name: nginx
    image: gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    ports:
      - containerPort: 8080
        name: http-web-svc

```
![alt text](image.png)

## Посмотрим на каком порте работает приложение в нашем поде
```
 kubectl exec -it hello-world-nginx -- sh
```
```
netstat -tulpn
```

![alt text](image-1.png)
РПаботает на порту 8080

## Пробросим порт


```
kubectl port-forward pod/hello-world-nginx 8080:8080
```
проверим работу 

```
curl localhost:8080
```
![alt text](image-2.png)



# Проверим работу сервиса
![alt text](image-3.png)
Приложение работает на порту 8080 
Сервис слушает 8000
Пробросим порт 8000 на 8000 порт сервиса 

```
kubectl port-forward service/netology-web-hello-world-nginx-service 8000:8000
```
![alt text](image-4.png)


проверим 

![alt text](image-5.png)# DevOps_Netology_Homework_11-kuber-2
