Welcome to the Cloud0 wiki!

ceci est un test je veux jsute voir comment fonction le wiki

d'accord ceci fontionne. Je ne sais pas si ceci fontionne bien ou non

Journal de Bord 

Oct-27

Xin a deja un compte amazon 

Oct- 28 

Je cree un compte amazon

J'ai pas mi ma carte de creidt ,car j'en est pas besoin pour utiliser le cloud amazon. je ne peut pas mettre de images malheuresement ,exept celle-ci:
![](https://media.corporate-ir.net/media_files/IROL/17/176060/Oct18/Amazon%20logo.PNG)

Oct-30

Realiser que pour vraiment bien faire un compte amazon il faut mettre les information de notre card de credit sur amazon

Your service sign-up is almost complete!
Thanks for signing up with Amazon Web Services. Your services may take up to 24 hours to fully activate. If you’re unable to access AWS services after that time, here are a few things you can do to expedite the process:

Make sure you provided all necessary information during signup. Complete your AWS registration.
Check your email to see if you have received any requests for additional information. If you have, please respond to those emails with the information requested.
Verify your credit card information is correct. Also, check your credit card activity to see if there’s a $1 authorization (this is not a charge). You may need to contact your card issuer to approve the authorization.
If the problem persists, please contact Support:

M'informer que ces informations sont sauvegarde dans une base de donners:https://forums.commentcamarche.net/forum/affich-13852205-amazone-fr-et-paypal#:~:text=le%20probl%C3%A8me%20avec%20amazone%20c,celles%20de%20votre%20carte%20visa.&text=AMAZON%20NE%20PREND%20PAS%20PAYPAL.



On va maintenenant travail sur google cloud

rendre compte que c'est la même chose
aussi pour azure

https://console.cloud.google.com/ ceci est le login

1-nov

Xin a perdu son internet



2-nov 
Faire les plan de demo pour cree un compte aws et jar
comme xin a perdu sont electriciter on a commit tout aujourd'hui

5 Nov vidéo : https://www.youtube.com/watch?v=6RrqytT0-I8 (apprendre comment utiliser AWS EC2 avec spring, dans le fond comprendre comme implémenter dans AWS) créer un carte de crédit prépayer avec RBC (http://www.rbcbanqueroyale.com/corpprepaid/features.html)

J'ai acheter une carte visa cadeau de vanilla(50$)
Le compte mazon me permete d'utiliser ses fonctionnaliter :)

06 Nov 
https://www.youtube.com/watch?v=rvxucBBDlPQ ici c'est pour utiliser le Elastic Beans
https://www.youtube.com/watch?v=8AuWB9o6bEo ceci nous a apris a upload un ficher jar dans un bucket S3

On a essayer d'utiliser le lambda ,mais notre jar est trop grand ,donc il fallait utiliser le service S3

Tester les fonctionnaliter des service s3

S3 fonctionner pour toute le monde pour qu'il telecharge se jar: https://test-s301.s3.ca-central-1.amazonaws.com/tuimspfcauppbj-0.0.1-SNAPSHOT.jar

Elastic beans ne fonctionne pas.

Il a des problems de https genre.
On peut upload mais les test ne fonctionner pas

Le plan de demo sur comme utiliser S3 fut fait.

8-nov
Plan démo de AWS service Elastic Beanstalk avec Xincependant, on a eu des problemes: ecrit dans le word on a essayé aussi avec RDS, mais on a realize qu'on doit payer, donc on a arrêtré

9 Nov
Deployer RDS avec notre projet:
video : 
https://www.youtube.com/watch?v=Ng_zi11N4_c (devployer RDS free tier avec Mysql)
https://www.youtube.com/watch?v=Tbf7F42tcBw (devployer RDS free tier avec Mysql)
refaire le jar, puisquil est trop gros
retester refaire reterster refaire 
tester rds avec notre jar fonctionne
faire s3 rendre compte que s3 ser a rien
refaire reterster refaire retester rrefaire retester 
Elastic bean

11 Nov
Plan démo avec Xin sur RDS

19Nov 

Parlait avec le prof sur le travailler a remettre

Il demande azure demain

Je panique

Je travailer sur azure maintenant

Je viens de update notre branche azure

https://www.youtube.com/watch?v=Eo4eCJ_PJ-w ceci m'aurait permit de d'employer azure dans le cloud ,mais azure n'accepter pas de carte prepayer ,alors WTF.

Xin va utiliser sa vrait carte de visa

Je vais faire un video sur le problems rencontrer avec azure ques ces server sont down,donc on va travailler avec google cloud

https://www.youtube.com/watch?v=ZiJkEAfvFUc ceci ma permir de mettre mon project dans un sql

video:
deployer notre projet spring boot sur app engine:
1- https://www.youtube.com/watch?v=qx_T6-EKkBE (il user cloud sdk et gcloud init)
2- https://www.youtube.com/watch?v=WT8pDwsmPSs (créer un porjet java directement avec le id de cloud)
3- https://www.youtube.com/watch?v=uPpMcG4txjM (utiliser le terminant du cloud et git clone notre projet)

4- https://www.youtube.com/watch?v=ZiJkEAfvFUc (lié google database avec mysql)
Ces video nous on permi mettre notre code github dans le google cloud ce qui nous a permit aussi de faire run le code dans le  cloud tecniquement.
Au a aussi peur faire un base de donenr sql avec google cloud

nov 22

deployer notre projet spring boot sur app service (Azure) lien: https://docs.microsoft.com/zh-tw/azure/app-service/deploy-ftp (site officiel de window qui t'aide pour utiliser pp services) https://filezilla-project.org/download.php?type=client (download FileZilla) docs.microsoft.com/zh-tw/azure/app-service/quickstart-java?pivots=platform-linux (copier le projet java derectement du github comme google cloud) vidédo: https://www.youtube.com/watch?v=7gJVMzfjHpQ (deploiement projet java sur Azure)

problemematique: 1- mon projet de java ne fonction plus, donc j'ai effacé et re git clone le projet 2- download FileZilla, mais au lien de donwload client, j'ai download server 3- à la dernière étap, c'est-à-dire vérifier si le projet web fonction, il ne fonctione pas, cependant sur auzre service et filezilla ils ont tous écrire réussir 4- probleme avec appache maven https://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException (site du problème)

En conclusion, est-ce qu'on peut créer un nouvelle projet avec crud, car le projet intégre est un peu trop gros et les permissions sont pas autorizées

Aussi implementation de sql avec azure https://www.youtube.com/watch?v=fJEfBqWwcL0

Tout fonctionne excepter mettre notre code avec ce sql.
Le problem est n'est pas nous c'est le project multitier

Comme xin la conclus il faut utilizer un code petit pour tester dans le futur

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
