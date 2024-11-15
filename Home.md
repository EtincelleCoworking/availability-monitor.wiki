Le projet est de permettre d’avoir un tableau de bord avec toutes les cabines et leur état de disponibilité. 

La solution envisagée : 

- avoir un boitier dans chaque cabine basé sur un [[Arduino Nano ESP32](https://store.arduino.cc/en-fr/products/nano-esp32)](https://store.arduino.cc/en-fr/products/nano-esp32) et d’un [[capteur de mouvement dans ce genre là](https://www.amazon.fr/AZDelivery-HC-SR501-ultrasons-T%C3%A9l%C3%A9m%C3%A8tre-Raspberry/dp/B07V9GFHFW/ref=sr_1_8)](https://www.amazon.fr/AZDelivery-HC-SR501-ultrasons-T%C3%A9l%C3%A9m%C3%A8tre-Raspberry/dp/B07V9GFHFW/ref=sr_1_8) qui remonte dans un service web :
    - qu’il est toujours vivant toute les minutes
    - quand il détecte un mouvement
- Le service web
    - avec une petite base de données  :
        - sensors (id, mac, created_at, last_seen_at, last_motion_at, name, location, last_dead_notification_at)
        - sensor_notification (id, sensor_id, created_at, is_motion)
    - les services suivants :
        - API : POST /api/alive qui sera le point de contact pour que les boitiers signalent qu’ils sont toujours vivants (pour détecter qu’un a été débranché, cassé, ou a perdu le WIFI)
            - met à jour la base de donnée (sensor.last_seen_at) et ajoute une nouvelle entrée dans sensor.notifications
        - API : POST /api/motion qui sera le point de contact pour signaler la détection d’un mouvement
            - Met à jour la table sensor (last_seen_at, last_motion_at)
            - Ajoute une nouvelle entrée dans sensor.notifications
            - Envoie une notification [[socket.io](http://socket.io/)](http://socket.io) pour informer de la détection
        - une page présentant l’état de disponibilité avec la liste de tous les capteurs et leur état (voir ci-dessous)
            - capte les notification [[socket.io](http://socket.io/)](http://socket.io) pour être informé des détections de mouvement et les capteurs déconnectés
            - a un timer pour mettre à jour les statuts en fonction de leur vivacité et dernier mouvement détecté
    - Un CRON détectera les capteurs “morts” et enverra une notification [[socket.io](http://socket.io/)](http://socket.io) pour les dashboards et sur le slack de l’équipe pour investigation.

Les différents états affichés des cabines : 

- noir : l’état est inconnu
*Pas eu de notification depuis plus de 15min*
- rouge : la cabine est occupée 
*Une détection de mouvement a eu lieu il y a moins de 5min*
- orange : la cabine est peut être disponible
*Une détection de mouvement a eu lieu entre 5 et 15min*
- vert : la cabine est disponible
L*a dernière détection de mouvement a eu lieu il y a plus de 15min*

Le champ location utilisera une nomenclature pour pouvoir organiser librement les capteurs sans contraindre la segmentation dans la base de données, par exemple : 

- toulouse.austerlitz.entrance.left
- toulouse.austerlitz.entrance.middle
- toulouse.austerlitz.entrance.right
- toulouse.austerlitz.large-open-space.big4
- toulouse.austerlitz.boxes.standup
- toulouse.austerlitz.boxes.left
- toulouse.austerlitz.boxes.middle
- toulouse.austerlitz.boxes.right
- toulouse.carmes.small-open-space.left
- toulouse.carmes.small-open-space.right
- toulouse.carmes.baobab.left
- toulouse.carmes.baobab.middle-left
- toulouse.carmes.baobab.middle-right
- toulouse.carmes.baobab.right