# Manual de Instalación y configuración de SonarQube usando Helm
***



1.	Agregar sonarqube a mi repositorio de Helm y actualizarlo mediante los siguientes comandos

helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube

helm repo update

2.	Si NO tiene creado un namespace créelo usando el siguiente comando:

kubectl create namespace devsecops

3.	Descargue los archivos del Repositorio mediante el siguiente comando:

helm pull sonarqube/sonarqube --untar

4.	Se creará la una carpeta llamada sonarqube que contendrá los manifiestos yaml, listar y acceder a la carpeta

 

5.	Abrir el archivo values.yaml y cambiar en persistence la línea enable: false por enable: true  y guardar el archivo


 

 

6.	Usar el siguiente comando para realizar la instalación de Sonarqube usando Helm con el archivo yaml  


helm install sonarqube -f values.yaml sonarqube/sonarqube -n devsecops







![](https://github.com/jcaroper10/devops/img1.png)












7.	Crear un archivo yaml con nombre ingress-sonarqube.yaml y pegar el siguiente contenido 

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    cert-manager.io/issuer: letsencrypt-prod
  name: ingress-sonarqube
  namespace: devsecops
spec:
  ingressClassName: nginx
  rules:
  - host: pub-sonarqube.everisdigital.com
    http:
      paths:
      - backend:
          service:
            name: sonarqube-sonarqube
            port:
              number: 9000
        path: /
        pathType: Prefix
  tls:
  - hosts:
    - pub-sonarqube.everisdigital.com
    secretName: pd-sonarqube-tls



8.	Cargar archivo en el moba-xterm 




9.	Luego guardar el archivo y ejecutar el siguiente comando para aplicar cambios

kubectl apply -f ingress-sonarqube.yaml 


10.	Obtener los ingress creados en el namespace devsecops con el siguiente comando 
Kubectl get ingress -n devsecops 


11.	Abrir el archivo host como administrador el cual estará en la siguiente ruta en windows :

C:\Windows\System32\drivers\etc


12.	Agregar la ip y el nombre y guardar el archivo 



13.	Luego Ingrese en su navegador a la siguiente url :

https://pub-sonarqube.everisdigital.com

![](https://github.com/jcaroper10/devops/blob/29c27753224514bbcfbdb668d02ccc14a7b6e86d/img1.png)





 


