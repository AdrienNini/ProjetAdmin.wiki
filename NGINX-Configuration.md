# Configuration : 

Pour ajouter un nouveau site web: 
1. Créer un nouveau fichier de configuration portant le nom du nouveau site (Ex: `nouveau-site.mondomaine.be`)
2. Écrire la configuration du nouveau site en se basant sur une configuration existante et en modifiant les données nécessaires (root et server_name)
3. Ajouter ce nouveau fichier au Dockerfile et ajouter la commande RUN correspondant à ce nouveau fichier <br>
Ex:
    ```
    ...
    COPY nouveau-site.mondomaine.be /etc/nginx/sites-available/
    RUN ln -s /etc/nginx/sites-available/nouveau-site.mondomaine.be /etc/nginx/sites-enabled/
    ...
    ```
4. Ajouter le nouveau site au niveau du DNS (Ex: `nouveau-site     IN   CNAME   serverWeb`)
5. Si vous souhaitez utiliser le protocole HTTPS, générez un nouveau certificat sur https://www.sslforfree.com/. Ensuite ajouter ce nouveau fichier au Dockerfile.