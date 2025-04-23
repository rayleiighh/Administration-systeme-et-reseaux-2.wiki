 !!! (Rapport corrigé et réécris par ChatGPT)
PROMPT envoyé à ChatGPT : Corrige les erreurs d'orthographe et fais en sorte que notre rapport ai la bonne forme (nous avons envoyé le template) !!! 

# 1. Bug report

## SpamAssassin ne détecte pas les mails comme spam même après configuration

**Description du bug :**
On a remarqué que malgré l'activation de SpamAssassin dans notre serveur mail, les mails suspects n’étaient pas marqués comme spam. Les en-têtes comme `X-Spam-Flag`, `X-Spam-Status` ou `X-Spam-Level` n’apparaissaient pas du tout dans les mails reçus. Du coup, le système ne faisait aucune distinction entre un vrai mail et un spam.

- **Ce qu'on attendait :** Voir les en-têtes marquant le mail comme spam, par exemple `X-Spam-Flag: YES`
- **Ce qu’on a eu :** Aucune trace de filtrage, même pour des mails typiquement suspects (comme ceux contenant "Viagra" ou la chaîne GTUBE)

```
X-Mozilla-Status: 0001
X-Mozilla-Status2: 00000000
Return-Path: <rayanebenlhaj@gmail.com>
Delivered-To: user1@m1-7.ephec-ti.be
Received: from mail.m1-7.ephec-ti.be
	by mail.m1-7.ephec-ti.be with LMTP
	id TuAIFGxg8mcQBQAAbjhRmA
	(envelope-from <rayanebenlhaj@gmail.com>)
	for <user1@m1-7.ephec-ti.be>; Sun, 06 Apr 2025 11:07:24 +0000
Received: from localhost (localhost [127.0.0.1])
	by mail.m1-7.ephec-ti.be (Postfix) with ESMTP id 4289089DE3
	for <user1@m1-7.ephec-ti.be>; Sun,  6 Apr 2025 11:07:24 +0000 (UTC)
Authentication-Results: mail.m1-7.ephec-ti.be; dmarc=pass (p=none dis=none) header.from=gmail.com
Authentication-Results: mail.m1-7.ephec-ti.be;
	dkim=pass (2048-bit key; unprotected) header.d=gmail.com header.i=@gmail.com header.a=rsa-sha256 header.s=20230601 header.b=YK5AUUaM;
	dkim-atps=neutral
Received-SPF: Pass (mailfrom) identity=mailfrom; client-ip=209.85.219.177; helo=mail-yb1-f177.google.com; envelope-from=rayanebenlhaj@gmail.com; receiver=m1-7.ephec-ti.be 
Received: from mail-yb1-f177.google.com (mail-yb1-f177.google.com [209.85.219.177])
	by mail.m1-7.ephec-ti.be (Postfix) with ESMTPS id 2F36189DE0
	for <user1@m1-7.ephec-ti.be>; Sun,  6 Apr 2025 11:07:22 +0000 (UTC)
Received: by mail-yb1-f177.google.com with SMTP id 3f1490d57ef6-e5dc299dee9so3250042276.3
        for <user1@m1-7.ephec-ti.be>; Sun, 06 Apr 2025 04:07:22 -0700 (PDT)
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
        d=gmail.com; s=20230601; t=1743937635; x=1744542435; darn=m1-7.ephec-ti.be;
        h=to:subject:message-id:date:from:mime-version:from:to:cc:subject
         :date:message-id:reply-to;
        bh=uaDrWeFKt6ENPqyouHFRza5XL7KnuArbmyKWZlWPwU4=;
        b=YK5AUUaMdXBWVTKJLvUgO6j9hgGgCSiRKlAGp/zc5P6QVhO6BJOuKJlJd967zt0gT7
         KcbM27y2st4ypbEK8SyesHPGcQ3vv8+yTkQaveB7t7akjgILGGQnWI8WxL8HSQ9QPPhn
         hV0+THARdai4BwovQ2lyGChXDv6wh4lno6hLU9Nw4kUs8gVtehxw72pHW2+IviWvPvMb
         G2WUe7GUKklNHAcEA8M5XFPLYGwYHWnsiiHsYnr9zw1dMBf1S/eCkur5iuppruthOcAY
         8u0EBaVhyssh3MwOLFFgnP7t+QCnF2lGy5KjSDrfKNSW2aZUNPjO0VSHecXtkigTvd9z
         IHNQ==
X-Google-DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
        d=1e100.net; s=20230601; t=1743937635; x=1744542435;
        h=to:subject:message-id:date:from:mime-version:x-gm-message-state
         :from:to:cc:subject:date:message-id:reply-to;
        bh=uaDrWeFKt6ENPqyouHFRza5XL7KnuArbmyKWZlWPwU4=;
        b=h3HbIP7KFeg84V8hNB+mVE2BTK7kNn5JY41fn8pKxaWfe2O7jn1TgPinYicugOxJul
         B4qAl4ij5Il7O6veKJYLIw4gl+Uxc1Pegre9L1Hrwv9EOGFYaxAZJ6ONAIWYX+k8GXBc
         3zZtWNbbMkCt26Ds9WeV66EueSt9h2E715kioPaBPrxsCkxT2gF0AbgJEDmTExMf9fML
         9Si8rpoysh2FCL3IaWCSFquqNQ6bsShKbaVhhultu9IIwv0FX+Y6skvFnTDUJTK1jEg1
         ytN2R7S60x8EO/aKu4y7pIwu4AgbSESTQTZXqKo5KpLN8Pqc6McKWD0KC6cVf8aMS6wp
         lRgw==
X-Gm-Message-State: AOJu0Yz9HEdi6a2k49pQUEkR6BQyiiHTWGyEHj5bhR1k8fvWEXCCbt1i
	HzriCdc0liHYKe0hLlhSvvmIvWrbXY4PG0z6sCsRR49qbkkCFYvlTXWFDvnMG9BHihazE4BZfQv
	wznahJipZflCyWtFUErQNERWlCkC/oWVX1zo=
X-Gm-Gg: ASbGncvwwqL7Ff+QMyn/eAlz/znz6g5zEd5YZDTiKi7gkkrYeeuF5sFE9H68ekbDWKs
	UsA0CaXeLYXEuWGOG15yyVRY7PctEbQN6BMMH3PYkUUghas7dzJS7f+KkyJY0XK/MNSP5iBg50s
	Eq4C+J+4AV7ynayQd3Cjk9hE8NecYde5X680eqiqybr96Lz8CnSjUCHJoVc87ltFkDqP6c
X-Google-Smtp-Source: AGHT+IFe7R4LSc4KYslCuFUMmP/MUfMk/HScRolVnaDO8IuAeQjkzYJ8BfB6EWJlrRg6jBBCGVw0xzXzFPX8u7lk4R4=
X-Received: by 2002:a05:6902:1a4a:b0:e6b:7aa8:59f9 with SMTP id
 3f1490d57ef6-e6e316eaabdmr8852992276.4.1743937635065; Sun, 06 Apr 2025
 04:07:15 -0700 (PDT)
MIME-Version: 1.0
From: Rayane Ben lhaj <rayanebenlhaj@gmail.com>
Date: Sun, 6 Apr 2025 13:07:04 +0200
X-Gm-Features: ATxdqUH6l1eRhZeAN6U0UX4aO-BYvoXDzyV7MujqzsWCy_1AMeBCx8viwZbGtIE
Message-ID: <CALQT6NZBwm14Pv2MF_J9BZzi04YGZOkx2MpnHcReTYctVcLnxA@mail.gmail.com>
Subject: Hello
To: user1@m1-7.ephec-ti.be
Content-Type: multipart/alternative; boundary="0000000000003fadd206321a1fc8"

--0000000000003fadd206321a1fc8
Content-Type: text/plain; charset="UTF-8"

Viagra! FREE!!! Act now, this is not a scam. Buy now!! Click here
http://scam.url.fake

--0000000000003fadd206321a1fc8
Content-Type: text/html; charset="UTF-8"

<div dir="ltr">Viagra! FREE!!! Act now, this is not a scam. Buy now!! Click here <a href="http://scam.url.fake">http://scam.url.fake</a><br></div>

--0000000000003fadd206321a1fc8--
```

**Contexte :**
- VPS avec serveur mail
- Image utilisée : `ghcr.io/docker-mailserver/docker-mailserver:latest`

**Infrastructure :**
- Un container Docker `mailserver` tournant sur le VPS

**Config utilisée :**
Fichier `mailserver.env` :
```env
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
SA_TAG=2.0
SA_TAG2=6.31
SA_KILL=10.0
```

**Comment reproduire :**
1. On active SpamAssassin dans `mailserver.env`
2. On redémarre le container mailserver
3. On s’envoie un mail avec le contenu GTUBE (le contenu GTUBE utilisé était copié depuis la doc officielle SpamAssassin)
4. On vérifie les en-têtes dans Thunderbird ou dans les logs

**Début d'analyse :**
- On a regardé les en-têtes d’un mail contenant GTUBE : rien du tout, pas de mention de spam alors que nous avions bien tout configuré. 
- Conclusion : soit SpamAssassin ne tournait pas, soit il ne pouvait pas modifier les mails 

![Image](https://github.com/user-attachments/assets/24e25a47-fbdd-4ae9-ad11-ab229f964acb)

---

# 2. Analyse du problème

## Symptôme 1 : Pas de tags Spam dans les en-têtes
- **Outil :** Thunderbird
- **Résultat :** Pas de `X-Spam-*`
- **Conclusion :** SpamAssassin ne traite pas les mails comme prévu

![Image](https://github.com/user-attachments/assets/f3a7ffc5-209d-46a1-9c89-4536e3c1de3a)

## Symptôme 2 : Vérif des logs
- **Commande :** `tail -f /var/log/mail.log`
- **Résultat :** Aucune trace de passage dans SpamAssassin
- **Conclusion :** Peut-être que le filtre Amavis (qui relaie les mails à SpamAssassin avant qu’ils soient délivrés) n’est même pas utilisé
- 
## Symptôme 3 : On check la config
Fichier `mailserver.env` :
```env
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
SA_TAG=2.0
SA_TAG2=6.31
SA_KILL=10.0
```
- **Conclusion :** Tout a l’air correct, donc le souci est surement due au fait que nous n'avions pas bien redémarré le compose.
---
## Symptôme 4 : On vérifie au niveau de la trace wireshark si tout est correct
Screenshot de la trace wireshark : 

![Image](https://github.com/user-attachments/assets/0248e04b-6000-4206-b066-23f4f11c143c)

- **Conclusion :** On observe une connexion réussie entre le client Thunderbird (192.168.1.237) et le serveur mail (54.36.182.211) sur le port 993 (IMAPS).
Le handshake TLS 1.3 est bien effectué, puis des paquets de type "Application Data" sont échangés, ce qui montre que les messages ont bien utilisé IMAP de manière sécurisée.
On a donc la  confirmation que le mail a été envoyé, reçu et lu correctement par le client. Donc ce n'est pas un problème au niveau du mail serveur.
---

# 3. Explication du bug

En fait, le problème ne venait pas d'une erreur de config dans le `mailserver.env,` mais plutôt d’un redémarrage incomplet de la stack Docker.
On pensait que docker restart suffisait, mais il faut bien faire un `docker-compose down && up -d` pour que tout soit pris en compte, notamment les services comme **Amavis** et **SpamAssassin**.

Une autre hypothèse était qu’un fichier override comme 50-user pouvait être nécessaire pour ajuster certains comportements, mais dans notre cas on n’a pas eu besoin d’en créer un. Juste un bon redémarrage propre a suffi à corriger le problème.

---

# 4. Solution appliquée

- Vérifier que `SpamAssassin` est bien activé dans `mailserver.env`
- Faire un vrai redémarrage complet :
```bash
docker-compose down
docker-compose up -d
```
- Envoyer un mail GTUBE depuis Gmail ou une autre adresse
- Relire les en-têtes dans Thunderbird

### Étape 4 : On renvoie un mail avec le texte GTUBE

---

# 5. Validation

## Étapes de test
1. Envoi d’un mail GTUBE depuis Gmail en mettant donc bien le code GTUBE dans le contenu du mail. 
2. Lecture des en-têtes dans Thunderbird en allant regarder le code source
3. Vérification des logs dans les fichiers de logs de la config `mailserver`


## Résultat
![Image](https://github.com/user-attachments/assets/89e492d1-7b76-44ad-bf2b-42cac47ba694)

