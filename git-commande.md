### Avant de faire un Push il faut passer les commandes suivants:
gitfetch && git rebase originr / main
 git push

# permission pour éditer les ficher 
ls -al
sudo chown www-data:www-data -R checkout/

### pour upgrade ubbuntu .  
sudo apt-get update && sudo apt-get upgrade 

### pour forcer le pull 
sudo git reset --hard origin/main
 
 