## Welcome to the jenkins-pipeline wiki!

### Download Jenkins 
https://updates.jenkins.io/download/war/2.354/jenkins.war

### Running jenkins 
1. `java -jar jenkins.war`
2. install jenkins using dafault plugin
3. get jenkins password cat `$HOME/.jenkins/secrets/initialAdminPassword`

### Install some plugin on jenkins
1. Blueocean (optional)
2. Rebuild (optional)
3. Cucumber

### Create SSH key on Jenkins Server
`ssh-keygen -t rsa -C "your-email@mail.com" -b 4096`

### Add deploy key to github
1. copy public key from ssh `cat id_rsa_qa_api.pub`
2. go to repository setting and add deploy key
![Screenshot from 2022-12-06 16-15-10](https://user-images.githubusercontent.com/3761490/205871983-0e9b737b-0845-4b9d-9b9c-eee4a324554e.png)

### Add Private Key to Jenkins Credentials using `SSH Username with private key`
![Screenshot from 2022-12-06 16-27-33](https://user-images.githubusercontent.com/3761490/205872767-b9ea7267-fd36-4099-9237-af6b485ce88c.png)

### Create Jenkins Job with jenkins pipeline using SCM 
![Screenshot from 2022-12-06 16-30-25](https://user-images.githubusercontent.com/3761490/205873337-2539ca49-e319-471d-a67c-b6f933c97013.png)
