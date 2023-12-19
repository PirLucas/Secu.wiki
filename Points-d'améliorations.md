1. Ajouter de la redondance au niveau du matériel réseau dans le but d'être plus résilient aux panne et garder les services opérationnels. 
   Dans le cas de ce travail la redondance n'était pas un facteur à prendre en compte mais dans la réalité il faudrait le faire.

2. Essayer de mettre en place et suivre au mieux les standards du milieu comme la norme ISO 27001.

3. Actuellement, les utilisateurs (*et leur certificat*) pour le VPN sont créés manuellement. Il pourrait être intéressant d'automatiser ce processus lorsqu'un médecin rentre dans l'entreprise.

4. Il est essentiel d'accroître la robustesse de notre infrastructure en utilisant une variété de pare-feu provenant de différentes marques. Cette diversification renforce la résilience du réseau en introduisant une couche de protection supplémentaire contre les attaques ciblées. En s'appuyant sur des solutions provenant de marques différentes, nous limitons les vulnérabilités potentielles inhérentes à une dépendance exclusive envers une seule solution de sécurité.

5.  L'implémentation de stratégies de groupe (GPO) et de politiques de sécurité spécifiques est nécessaire pour élever le niveau de sécurité des informations sensibles. En particulier, il est recommandé de mettre en place des directives contraignantes pour les utilisateurs, tels que les secrétaires et les médecins, en les obligeant à adopter des mots de passe robustes et à les actualiser régulièrement.

6. La mise en œuvre de filtres DNS stricts est une étape cruciale. Accepter uniquement les réponses DNS correctement signées avec DNSSEC renforce l'intégrité du processus de résolution des noms de domaine, minimisant ainsi le risque d'attaques de détournement de trafic DNS.

7. Acquérir un nom de domaine spécifique, tel que ".be", et d'utiliser un sous-domaine de ce domaine nouvellement acquis pour l'intranet. Par exemple, plutôt que d'utiliser le domaine "meditechbelgica.lab", opter pour un sous-domaine tel que "intranet.meditechbelgica.be"

8. Empêcher l'utilisation de Telnet sur les machines (*enlever Telnet*), favoriser l'accès via SSH par l'IT.

9. Création d'un VLAN IT dans le but de pouvoir configurer les switchs et firewalls autrement quand se branchant directement.