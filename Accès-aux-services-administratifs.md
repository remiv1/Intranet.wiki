# La Page d'administration

Lorsque vous arrivez sur l'espace administratif, vous êtes invités à aller sur l'un des trois accès :
1. Déposer un document pour signature
2. Accéder à la liste des documents à signer (non construit)
3. Créer un document à faire signer depuis un modèle (non construit)

## Déposer un document pour signature

<img width="1209" height="392" alt="image" src="https://github.com/user-attachments/assets/c5581a83-f7f3-42ae-b5d1-a2475e6f5e0c" />

> La dépose de document nécessite d'être habilité administratif.
> En revanche, il n'est pas nécessaire d'avoir cette habilitation pour accéder à la signature.

### Téléversement du document

Lorsque vous appuyez sur le bouton, une fenêtre modale vous propose de parcourir votre ordinateur pour verser un document PDF.

<img width="905" height="402" alt="image" src="https://github.com/user-attachments/assets/0625c900-9e9b-4aa8-838a-d07d89142bf9" />

Une fois le document versé, vous êtes dirigé sur la page permettant la disposition des points de signatures. Pour chaque point posé, il vous faut désigner un signataire parmi la liste proposée. Il faut après valider chaque point et vous pourrez alors paramétrer le document.

<img width="1295" height="558" alt="image" src="https://github.com/user-attachments/assets/7ba3778e-bbdc-42dc-92bf-2818e8f52ee9" />

> Par la suite nous installerons un système de filtrage de liste.

Le paramétrage se fait par une fenêtre modale.

<img width="1018" height="816" alt="image" src="https://github.com/user-attachments/assets/0dae4316-0e84-4a46-a14f-65807f097622" />

Paramètres attendus :
* Nom du document
* Type (suivant la liste)
* Sous-type du document (libre)
* Priorité (Basse, Normale, Haute, Urgente)
* Echéance de signature (1 à 15 jours)
* Durée d'archivage (suivant durée légale du document max 3650 jours)
* [Optionnel] Description

Lorsque vous cliquez sur 'Envoyer pour signature', un mail d'invitation est envoyé au(x) signataire(s).

### Signature du document

Vous recevez un mail vous invitant à signer sur ce modèle

<img width="1071" height="691" alt="image" src="https://github.com/user-attachments/assets/bf62a20f-85f1-43c0-9d26-933b7f9afde3" />

A la réception du mail, vous pouvez cliquer sur le lien pour accéder à la page de connexion. Vous arrivez alors sur cette page

<img width="1237" height="883" alt="image" src="https://github.com/user-attachments/assets/dbdedc47-ced6-4616-af3c-c383108ef66e" />

Une fois que vous avez fait défiler le document jusqu'en bas, vous pouvez accéder à la signature

<img width="1252" height="782" alt="image" src="https://github.com/user-attachments/assets/3eb954f6-7c5a-4ee6-9d96-98ef745206fb" />

Après avoir coché les trois cases d'acceptation, vous pourrez accéder à la fenêtre modale de signature en cliquant sur Procéder à la signature.

<img width="1252" height="834" alt="image" src="https://github.com/user-attachments/assets/c4dd9865-4a32-47b8-8275-7d8212813891" />

Lors du clic, un code OTP est envoyé par mail au signataire. Il suffit alors de signer et de recopier le code OTP pour valider.

> Quand le dernier signataire a réalisé la signature électronique, le document signé est alors envoyé par mail à l'expéditeur et à l'ensemble des signataires et conservé en base de données durant la période d'archivage définie.

<img width="1331" height="714" alt="image" src="https://github.com/user-attachments/assets/f187d338-104a-43f6-a90d-f959e592dd26" />

<img width="741" height="441" alt="image" src="https://github.com/user-attachments/assets/0668cf63-cde4-4136-8d7f-d21ac92bdc23" />
