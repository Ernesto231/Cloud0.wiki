Journal de bord


23 Oct
On a fait le plan en bref (on a décidé qu’est-ce qu’on va faire pendant les 6 semaines et séparer les 3 sujets)

25 Oct
Plan :
Préciser les story de chaque semaine (qu’est-ce qu’on doit faire) 


Github :
Créer un repository sur GITHUB
Push le Plan
	Trello :
Mettre les objectifs dans Trello

27 Oct :
Xin crée un acc de AWS (https://portal.aws.amazon.com/billing/signup#/start)
(mais, arrêter à la denière étap, car il a besoin une card de crédit, est que je ne sais pas si je dois payer ou non $/mois)

Apprendre comment utiliser cloud aws (https://aws.amazon.com/fr/what-is-cloud-computing/?nc1=h_ls)
1- comprendre qu'est-ce que cloud aws est.
2- Qui utilise le cloud computing.
3- Avantages du cloud computing.

30 Oct :
Décider de commencer avec google cloud en premier (https://cloud.google.com)
Créer un acc de google cloud (xin et Ernesto)
rencontrer le même problème que AWS, on doit ajouter notre crad de crédit ...

Créer un acc de Azure could (https://azure.microsoft.com/en-us/services/cloud-services/)
rencontrer le même problème que AWS, on doit ajouter notre crad de crédit ...

Donc, on a décidé pour la première semaine, on apprendre juste comment utiliser le .jar de notre projet intégre (cependant il y a beaucoup de bug, ex: les bugs des testes et il y a beacoup de merge à faire aussi) et apprendre comment utiliser les servies des chaques cloud.
1- leur fonctionnalité
2- comment implémenter

1 Nov
écrire le démo pour comment installer jar du projet (avec ERnesto), mais xin n'a pas peut push, car une panne d'électricité est arrivé.

2 Nov
corriger les erreurs français du démo et push le word dans GITHUB
AWS: on a réalisé qu'on n'a même pas besoin d'inscrire la card de crédit pour login. Dans le fond, quand on est arrivé èa l'étap pour inscrire notre card de crédit, on peut déjà quuitte la page, et login dans AWS.
Donc, on redécide de commecer avec AWS cloud, après Google cloud
Plan démo sur créer un acc de AWS "Cloud" avec Ernesto 

5 Nov
vidéo : 
https://www.youtube.com/watch?v=6RrqytT0-I8 (apprendre comment utiliser AWS EC2 avec spring, dans le fond comprendre comme implémenter dans AWS)
créer un carte de crédit prépayer avec RBC (http://www.rbcbanqueroyale.com/corpprepaid/features.html) (cependant, Ernesto a acheté une carte, donc j'arrête)

6 Nov
Plan démo de AWS service s3 avec Ernesto
Bug: on est bloqué dans devolp avec Elastic Beanstalk (dans le fond, il y a des problemes avec le http), on voulait faire aussi avec lambda, mais notre file jar est trop gros
video : 
https://www.youtube.com/watch?v=PKjbuxnispM&t=243s (mettre le projet avec Elastic Beanstalk) failed
https://www.youtube.com/watch?v=L3dYocCSU-E&t=879s (mettre le file jar sur S3 de AWS) réussi

8 Nov
Plan démo de AWS service Elastic Beanstalk avec Ernesto
cependant, on a eu des problemes: ecrit dans le word
on a essayé aussi avec RDS, mais on a realize qu'on doit payer, donc on a arrêtré

9 Nov
Deployer RDS avec notre projet:
video : 
https://www.youtube.com/watch?v=Ng_zi11N4_c (devployer RDS free tier avec Mysql)
https://www.youtube.com/watch?v=Tbf7F42tcBw (devployer RDS free tier avec Mysql)
refaire le jar, puisquil est trop gros

11 Nov
Plan démo avec Ernesto sur RDS

13 Nov
clean trello, mettre le temps terminé sur les taches done.

18 
Nov préparation Acc auzre (rencotre probl, infinie loading pour inscrire les infos de cart crédit)
On décide de commencer avec Google cloud
Vidéo: https://signup.azure.com/signup?offer=ms-azr-0044p&appId=102&ref=azureplat-generic&redirectURL=https:%2F%2Fazure.microsoft.com%2Fen-us%2Fget-started%2Fwelcome-to-azure%2F&l=en-us (deployer projet sprint boot sur azure service)

19 Nov
on a retesté pour inscrire un acc de azure, mais on a encoré le même probl, infinie loading...
plan démo créer un acc de google cloud service
plan démo app engine
plan démo databse mysel

video:
deployer notre projet spring boot sur app engine:
1- https://www.youtube.com/watch?v=qx_T6-EKkBE (il user cloud sdk et gcloud init)
2- https://www.youtube.com/watch?v=WT8pDwsmPSs (créer un porjet java directement avec le id de cloud)
3- https://www.youtube.com/watch?v=uPpMcG4txjM (utiliser le terminant du cloud et git clone notre projet)
4- https://www.youtube.com/watch?v=ZiJkEAfvFUc (lié google database avec mysql)

22 Nov
Démo:
créer acc azure
App service
database sql

deployer notre projet spring boot sur app service (Azure)
lien: 
https://docs.microsoft.com/zh-tw/azure/app-service/deploy-ftp (site officiel de window qui t'aide pour utiliser pp services)
https://filezilla-project.org/download.php?type=client (download FileZilla)
docs.microsoft.com/zh-tw/azure/app-service/quickstart-java?pivots=platform-linux (copier le projet java derectement du github comme google cloud)
vidédo:
https://www.youtube.com/watch?v=7gJVMzfjHpQ (deploiement projet java sur Azure)

problemematique:
1- mon projet de java ne fonction plus, donc j'ai effacé et re git clone le projet
2- download FileZilla, mais au lien de donwload client, j'ai download server
3- à la dernière étap, c'est-à-dire vérifier si le projet web fonction, il ne fonctione pas, cependant sur auzre service et filezilla ils ont tous écrire réussir
4- probleme avec appache maven 
https://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException (site du problème)

En conclusion, est-ce qu'on peut créer un nouvelle projet avec crud, car le projet intégre est un peu trop gros et les permissions sont pas autorizées

23 Nov
update trello, mettre les tash plan démo google et azure à done
créer new tash, corriger bugs et chercher les avantages/ désavantages de chaque cloud

bug fix:
mysql: sur google et azure
dans application.properties: ajouter server timezone
hybernate ajouter creat-drop
et changer version mysql 5 à 8

28, 29 Nov
Chercher les avantages et les désavantages de AWS

Site, Commentaire sur AWS :
- https://aws.amazon.com/fr/application-hosting/benefits/ (avatanges)
- https://www.ideematic.com/actualites/2017/12/avantages-cloud-computing-entreprises/#:~:text=Le%20cloud%20computing%20est%20en,aux%20entreprises%20et%20aux%20utilisateurs. (avantages)
- https://fr.hostadvice.com/hosting-company/amazon-web-services-reviews/(désavantages)
- https://portal.aws.amazon.com/billing/signup?type=resubscribe#/paymentinformation (type de payement)

30 Nov, 1 Déc
Chercher les avantages et les désavantages de Google
Site, Commentaire sur Google :
- https://www.capterra.fr/reviews/170983/google-cloud-platform (les commentaires sur google cloud service)

2, 3 Déc
Chercher les avantages et les désavantages de azure
Site, Commentaire sur Azure : 
- https://www.websiteplanet.com/web-hosting/microsoft-azure/#features (les commentaires sur azure)

10 Déc
PowerPoint pour notre présentation (cependant on ne peut pas push un ppt sur git)
Trello:
mettre tous les tash done à done

Site:
Définition cloud :
https://www.lebigdata.fr/definition-cloud-computing 
https://www.ideematic.com/actualites/2017/12/avantages-cloud-computing entreprises/#:~:text=Le%20cloud%20computing%20est%20en,aux%20entreprises%20et%20aux%20utilisateurs
