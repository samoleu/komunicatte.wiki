# Clonando o Repositório
Para clonar o repositório use:
```
git clone https://github.com/samoleu/samuzap.git
```

# Instalando as depedências
Para instalar as depedências do projeto é necessário executar o seguinte comando no repositõrio raiz do projeto:
```
npm i
```

# Definindo variáveis locais
Como o projeto utiliza algumns recursos de APIs de terceiros é necessário que sejam definidas as váriaveis do ambiente local, para isso criaremos o arquivo `.env.local` no diretório raiz do projeto.
O arquivo deve conter as seguintes variáveis:
```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<SECRET KEY>
CLERK_SECRET_KEY=<SECRET KEY>
```
OBS: se não possuir as chaves, entre em contato com @jhonatademuner.

# Rodando o projeto
Para rodar o projeto localmente em modo de desenvolvimento, execute o seguinte comando no diretório raiz do projeto:
```
npm run dev
```


