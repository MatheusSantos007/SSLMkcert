# SSLMkcert
Este repositório contém as instruções passo a passo para configurar certificados SSL localmente confiáveis usando o mkcert e o Nginx em um ambiente de desenvolvimento Debian.

O mkcert é uma ferramenta simples e de configuração zero para criar certificados SSL/TLS confiáveis para uso em desenvolvimento local.

Pré-requisitos
Um sistema operacional baseado em Debian (como Debian, Ubuntu ou derivados).

sudo configurado.
Nginx instalado.

O utilitário libnss3-tools (necessário para o mkcert funcionar com navegadores baseados em NSS como Firefox).

# Instalar Nginx (se ainda não estiver instalado)
sudo apt update
sudo apt install nginx -y

# Instalar dependência do mkcert
sudo apt install libnss3-tools -y
Passo 1: Instalação do mkcert
usaremos o método de download do binário do GitHub, que é amplamente compatível com as distribuições Debian/Ubuntu.

Baixar o binário:

# Obter a última versão para Linux AMD64
MKCERT_VERSION=$(curl -s https://api.github.com/repos/FiloSottile/mkcert/releases/latest | grep -oP '"tag_name": "\K(.*)(?=")')
wget -O mkcert "https://github.com/FiloSottile/mkcert/releases/download/${MKCERT_VERSION}/mkcert-${MKCERT_VERSION}-linux-amd64"

Tornar executável e mover para o PATH:
chmod +x mkcert
sudo mv mkcert /usr/local/bin/

Verificar a instalação:
mkcert -version

Passo 2: Instalar a Autoridade Certificadora Local (CA)


O mkcert precisa instalar uma Autoridade Certificadora (CA) raiz local no seu sistema operacional e nos seus navegadores para que os certificados gerados sejam confiáveis.
mkcert -install

Você deve ver uma saída como:
Created a new local CA 💥
The local CA is now installed in the system trust store! ⚡️
The local CA is now installed in the Firefox and/or Chrome/Chromium trust store (requires browser restart)! 🦊


Você pode encontrar o caminho onde a CA raiz foi instalada executando:
mkcert -CAROOT

Passo 3: Geração do Certificado SSL
gerar os arquivos de certificado e chave privada para o seu domínio local. Por exemplo, vamos usar local.dev e localhost.

Criar um diretório para armazenar os certificados:

mkdir -p ~/.ssl/local.dev
cd ~/.ssl/local.dev

Gerar o certificado:
mkcert local.dev localhost 127.0.0.1 ::1

Isso criará dois arquivos no diretório atual:
local.dev+3.pem (O certificado SSL)
local.dev+3-key.pem (A chave privada)

Ajustar o arquivo /etc/hosts:
Para que o seu sistema operacional saiba onde encontrar local.dev, você precisa mapeá-lo para o seu endereço local (127.0.0.1).
sudo nano /etc/hosts

Adicione a seguinte linha ao final do arquivo:
127.0.0.1       local.dev

Salve e feche o arquivo.

Passo 4: Configuração do Nginx
configurar o Nginx para usar o novo certificado e chave.

Criar o arquivo de configuração do Nginx (exemplo: para Debian/Ubuntu, em sites-available):
sudo nano /etc/nginx/sites-available/local.dev.conf

Adicionar a configuração de SSL. Lembre-se de substituir o <nome-do-usuario> e os nomes dos arquivos .pem pelos corretos gerados no Passo 3.

Nginx

server {
    # Redireciona HTTP para HTTPS
    listen 80;
    server_name local.dev;
    return 301 https://$host$request_uri;
}

server {
    # Configuração HTTPS
    listen 443 ssl;
    server_name local.dev;

    # -----------------------------------------------------
    # ATENÇÃO: SUBSTITUA O <nome-do-usuario> E OS NOMES .pem ABAIXO
    # -----------------------------------------------------
    ssl_certificate /home/<nome-do-usuario>/.ssl/local.dev/local.dev+3.pem;
    ssl_certificate_key /home/<nome-do-usuario>/.ssl/local.dev/local.dev+3-key.pem;

    # Configurações SSL básicas (opcional, mas recomendado)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;

    # Conteúdo do seu site (pode ser um proxy ou um root)
    root /var/www/html/local.dev;
    index index.html index.htm;

    location / {
        # Se for um proxy para uma aplicação (ex: rodando na porta 3000):
        # proxy_pass http://localhost:3000;
        # Se for um root simples (como neste exemplo):
        try_files $uri $uri/ =404;
    }
}

Criar o link simbólico para habilitar o site:

sudo ln -s /etc/nginx/sites-available/local.dev.conf /etc/nginx/sites-enabled/

Criar um diretório de teste para o root (se você estiver usando a configuração de root):
sudo mkdir -p /var/www/html/local.dev
echo "<h1>SSL local com MKCert e Nginx está funcionando!</h1>" | sudo tee /var/www/html/local.dev/index.html

Testar a configuração e recarregar o Nginx:
sudo nginx -t
sudo systemctl reload nginx

Passo 5: Testar o Acesso
Abra seu navegador (você pode precisar reiniciá-lo) e acesse:
https://local.dev

https://local.dev

Você deverá ver a mensagem "SSL local com MKCert e Nginx está funcionando!" e o ícone de cadeado verde/seguro, indicando que o certificado é confiável.
