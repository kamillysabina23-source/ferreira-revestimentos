# ferreira-revestimentos 
# passo 1: entre na pasta do site (já descompactada)
cd /caminho/para/pasta/do/site

# passo 2: inicializar e enviar para o GitHub
git init
git add .
git commit -m "Site Ferreira Revestimentos - primeiro deploy"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/REPO.git
git push -u origin main
