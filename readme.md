
<center><h1><b>Mise en place d'un VPN sur PfSense</b></h1></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/logo.png"></center>

- - -

<h2><u>Étape 1</u> : Création du certificat</h2>
<p>
Tout d'abord, rejoignez la page <b>Certificates</b> dans le menu <b>System</b>.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn1.png"></center>

<br>

<p>
Puis dans la page <b>Authorities</b>, cliquez sur "Add".
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn2.png"></center>

<br>

<p>
Donnez une description à votre autorité et remplissez quelques informations si vous le souhaitez.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn3.png"></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn4.png"></center>

<br>

<p>
Après avoir enregistrer, cliquez sur l'onglet <b>Certificates</b>, et ajoutez un nouveau certificat.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn5.png"></center>

<br>

<p>
Comme auparavant, indiquez une description au certificat et enregistrez.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn6.png"></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn7.png"></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/vpn8.png"></center>

- - - 

<h2><u>Étape 2</u> : Création du certificat utilisateur</h2>
<p>
Nous irons dans un premier temps créer un utilisateur. Pour ce faire, nous retournerons dans le menu <b>System</b> puis <b>User Manager</b>.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user.png"></center>

<br>

<p>
Sur la page, cliquez sur "Add".
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user1.png"></center>

<br>

<p>
Puis, renseignons les informations de notre utilisateur dans cette page avec son identifiant ainsi que son mot de passe. De plus, veillez à cocher la case "<b>Click to create a user certificate</b>" (très important).
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user2.png"></center>

<br>

<p>
Donnez une description au certificat utilisateur et veillez à bien avoir sélectionner le certificat d'autorité correspondant et enregistrez.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user3.png"></center>


<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user4.png"></center>

<br>

<p>
Voici ce que vous devriez voir apparaître sur vos deux pages de certificat.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user5.png"></center>


<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/user6.png"></center>


- - - 

<h2><u>Étape 3</u> : Configuration d'OpenVPN</h2>

<p>
Enfin, il nous reste plus qu'à exporter la configuration pour les clients. <br>
Toujours sur PfSense, cliquez sur <b>VPN</b> puis <b>OpenVPN</b>.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open1.png"></center>

<br>
<p>
Sur la page OpenVPN, cliquez sur <b>Wizards</b>.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open2.png"></center>

<br>

<p>
Laissez le type de serveur sur "<b>Local User Access</b>" sauf si vous avez un serveur LDAP ou bien RADIUS. Nous n'en avons pas besoin pour ce TP alors nous resterons en local.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open3.png"></center>

<br>

<p>
On sélectionne le certificat d'autorité que nous avons configuré plus tôt.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open4.png"></center>

<br>

<p>
De même pour le certificat serveur.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open5.png"></center>

<br>

<p>
Enfin, donnez une description à votre VPN, on laisse par défaut les autres paramètres.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open6.png"></center>

<br>

<p>
Dans la partie "<b>Tunnel Settings</b>", rajoutez l'adresse virtuel que vous souhaitez (20.0.20.0/24 dans mon cas) et dans le champ "<b>IPv4 Local Network</b>" indiquez les adresses réseaux que le client VPN pourra parcourir au sein de votre LAN.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open7.png"></center>

<br>

<p>
Enfin, cochez les deux cases qui permettront de créer automatiquement deux règles : une règle qui <b>autorise à se connecter depuis n'importe quel client sur Internet</b> et une règle <b>autorisant tout le trafic des clients connectés à passer dans l'instance du tunnel VPN.</b>
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/open8.png"></center>

<br>

<p>
Voici le résultat que vous devriez avoir.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/result1.png"></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/result2.png"></center>

- - - 

<h2><u>Étape 4</u> : Exportation de la config VPN</h2>

<p>
Nous voici dans la dernière partie de la configuration du VPN, cliquez sur "<b>Client Export</b>" dans le menu <b>OpenVPN</b>.
</p>






<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/client1.png"></center>

<br>

<p>
Descendez jusqu'en bas de la page, et sélectionnez l'export souhaité. <br>
Dans mon cas, j'utiliserai le bundle Viscosity pour MacOS.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/client2.png"></center>

- - - 

<h2><u>Étape 5</u> : Test avec un client</h2>

<p>
On récupère les fichiers téléchargés depuis la page <b>Client Export</b> et on exécute le fichier "<b>.visc</b>".
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/connexion1.png"></center>

<br>

<p>
Vous verrez un message vous indiquant que la configuration a été importé avec succès.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/connexion2.png" width="300"></center>

<br>
<p>
Enfin, on clique sur l'icône de Viscosity puis on sélectionne le VPN que nous avons configuré.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/connexion3.png" width="500"></center>

<br>
<p>
Renseignez l'identifiant et mot de passe de l'utilisateur que nous avons configuré.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/connexion4.png" width="400"></center>

<br>

<p>
Nous voici connecté au VPN que nous avons configuré. <br>
Celui-ci indique bien l'adresse virtuel que nous avions indiqué plus tôt : <b>20.0.20.0/24</b>.
</p>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/connexion5.png" width="500"></center>


<p>
En conclusion, nous avons mis en place un VPN afin de pouvoir accéder au réseau LAN pour nos utilisateurs en dehors de notre réseau.
</p>

- - - 

<center><h1>TRIOUX Jimmy - BTS SIO2 SISR</h1></center>

<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/logo-saint-luc.png" width="250"></center>
<center><img src="file:///Users/moon/Documents/Coffre/SIO/TP VPN/screens/logo-sio.png" width="200"></center>



