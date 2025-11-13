
#  Présentation orale – Azure Blob Storage & Monitoring  
**Durée totale : ~10 minutes**  
**Équipe : Rayane · Saad · Mohamed**  

---

##  Slide 1 – Titre (Rayane – 30 sec)
> Bonjour à tous !  
> Nous sommes **Rayane, Saad et Mohamed**, et aujourd’hui on va vous présenter notre travail sur **Azure Blob Storage & Monitoring**.  
>  
> C’est un sujet qui nous permet de comprendre comment **Microsoft Azure** gère à la fois **le stockage de données** et **la supervision des services cloud**, des éléments essentiels dans la **gestion de projet informatique moderne**.

---

##  Slide 2 – Cloud et Azure (Rayane – 1 min 30)
> Pour commencer, un petit rappel sur ce qu’est le **cloud computing**.  
>  
> Le cloud, c’est tout simplement l’hébergement de **services à distance** : cela permet d’accéder à ses données **de n’importe où**, à **tout moment**, sans avoir besoin d’un serveur local.  
>  
> L’un des grands avantages du cloud, c’est aussi la **facturation à l’usage** : on ne paie que ce qu’on consomme.  
>  
> Parmi les plus grandes plateformes cloud du monde, on retrouve **Microsoft Azure**, qui propose des centaines de services :  
> hébergement de sites web, intelligence artificielle, virtualisation, bases de données, monitoring…  
>  
> Dans notre cas, on s’est concentrés sur deux services : **Azure Blob Storage** pour le stockage, et **Azure Monitor** pour la supervision.

---

##  Slide 3 – Azure Blob Storage (Saad – 2 min)
> Azure Blob Storage est un service de **stockage d’objets** dans le cloud.  
>  
> Le mot *Blob* signifie *Binary Large Object*, c’est-à-dire un **fichier volumineux** : image, vidéo, document, ou sauvegarde.  
>  
> Ce service est **sécurisé**, **hautement disponible** (99,9 %) et **scalable**, ce qui veut dire qu’on peut augmenter la capacité à tout moment.  
>  
> Il existe **trois types de blobs** :  
> - Les **blocs blobs**, utilisés pour les fichiers classiques,  
> - Les **append blobs**, pour les journaux ou les logs,  
> - Et les **page blobs**, utilisés pour les disques virtuels.  
>  
> En résumé, Blob Storage permet de **stocker toutes sortes de données** de manière fiable, rapide et entièrement gérée par Microsoft Azure.

---

##  Slide 4 – Cas d’usage et avantages (Saad – 1 min 30)
> Ce service est utilisé dans de nombreux contextes.  
>  
> Par exemple :  
> - La **sauvegarde d’entreprise**, pour éviter toute perte de données,  
> - L’**hébergement d’images** pour des sites web,  
> - Ou encore le **stockage de logs** et de **backups** techniques.  
>  
> Ses **principaux avantages** sont :  
> - Une **facturation selon l’usage**,  
> - Une **sécurité renforcée** avec chiffrement automatique,  
> - Et le fait qu’il n’y a **aucune infrastructure à gérer**, tout est maintenu par Microsoft.  
>  
> C’est donc une solution idéale pour un chef de projet : simple, fiable et rentable.

---

##  Slide 5 – Démo (Saad – 1 min)
> On a donc réalisé une petite démo :  
>  
> - On a créé un **compte de stockage Azure**,  
> - Puis un **container** nommé *demo*,  
> - Et on y a ajouté une **image**.  
>  
> Cette image est désormais **hébergée dans le cloud Azure**, sécurisée et répliquée sur plusieurs serveurs.  
>  
> Même si l’accès public est désactivé, elle est bien **stockée et supervisée par Microsoft Azure**.

---

##  Slide 6 – Azure Monitor (Mohamed – 2 min)
> Une fois les données stockées, il faut pouvoir **les surveiller et les gérer efficacement**.  
>  
> C’est là qu’intervient **Azure Monitor**, un service de **monitoring centralisé**.  
>  
> Il permet de :  
> - **Suivre les performances** du service,  
> - **Visualiser les logs** d’activité,  
> - Et **créer des alertes automatiques**.  
>  
> C’est un outil très important pour un **chef de projet**, car il permet de s’assurer que les services sont disponibles et performants.  
>  
> Par exemple, on peut recevoir une alerte si un utilisateur accède trop souvent à un fichier, ou si un service consomme trop de ressources.

---

##  Slide 7 – Démo (Mohamed – 1 min)
> Dans notre démo, on a ouvert **Azure Monitor** relié à notre compte de stockage.  
>  
> On peut y voir des **graphiques** qui affichent le **nombre de transactions**, la **capacité utilisée**, et les **temps de réponse**.  
>  
> On peut aussi configurer des **règles d’alerte** : par exemple, être notifié quand le stockage dépasse un certain volume.  
>  
> Grâce à ça, un chef de projet peut **anticiper les incidents** avant qu’ils ne deviennent critiques.

---

##  Slide 8 – Gestion de projet et valeur ajoutée (Rayane – 1 min)
> Ce qui rend ce duo intéressant, c’est sa **valeur ajoutée pour la gestion de projet**.  
>  
> Azure Monitor et Blob Storage offrent :  
> - Le **suivi des performances**,  
> - Le **contrôle des coûts**,  
> - L’**automatisation des alertes**,  
> - Et l’**anticipation des risques**.  
>  
> En d’autres termes, on ne se contente plus de stocker des fichiers, on **pilote un vrai service cloud** avec une vision claire sur la qualité et la fiabilité du système.

---

##  Slide 9 – Conclusion (Mohamed – 30 sec)
> Pour conclure, **Azure Blob Storage** garantit un **stockage fiable et sécurisé**,  
> et **Azure Monitor** assure une **supervision complète et proactive**.  
>  
> Ensemble, ces deux services représentent une solution parfaite pour la **gestion moderne des projets cloud**.  
>  
> Merci pour votre attention !

---

##  Répartition du temps
| Intervenant | Partie | Temps approximatif |
|--------------|--------|--------------------|
| **Rayane** | Intro + Gestion de projet | ~3 min |
| **Saad** | Blob Storage + Démo | ~4 min |
| **Mohamed** | Monitor + Démo + Conclusion | ~3 min |
| **Total** |  | **≈ 10 min** |