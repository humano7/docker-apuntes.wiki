# Apuntes para la Instalación de Docker

Palabras Claves de este capitulo:
* DOCKER
* RUN

`sudo apt-get update`
`sudo apt-get remove docker docker-engine docker.io containerd runc`
   
   
`sudo apt-get update`

`sudo apt-get install \`
    `apt-transport-https \`
    `ca-certificates \`
    `curl \`
    `gnupg2 \`
    `software-properties-common`

`curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -`

`sudo apt-key fingerprint 0EBFCD88`

    
`sudo add-apt-repository \`
   `"deb [arch=amd64] https://download.docker.com/linux/debian \`
   `$(lsb_release -cs) \`
   `stable"`


;Para dejar de ocupar sudo al ejecutar docker se puede ejecutar el siguiente comando
`sudo usermod -aG docker <user>`


;Para probar que este instalado docker
`docker run hello-world`

;o con sudo si aun no ejecutaron el paso anterior
`sudo docker run hello-world`

;Para desinstalar docker
`sudo apt-get purge docker-ce`
`sudo rm -rf /var/lib/docker`