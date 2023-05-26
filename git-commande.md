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

### serveur distant serinity
ssh -t ubuntu@51.75.125.60 -p 55555

### deboger sur le serveur 
docker compose logs -f --tails wordpress 

### git commit avec un nano 
`git commit --amend`
 
 ### git stash 
pour enregistrer les commit  
`git stash -u`
pour remetter les commit
`git stash pop` 

### pour changer le message des commit
 `git rebase -i HEAD~7`