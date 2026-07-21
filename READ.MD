 clone do Pinterest desenvolvido com **Python** utilizando o framework **Flask**, permitindo que usuários criem contas, façam login, publiquem imagens e visualizem um feed semelhante ao da plataforma original.

---

## 📖 Sobre o projeto

O objetivo deste projeto foi praticar o desenvolvimento de aplicações web utilizando Flask, aplicando conceitos como autenticação de usuários, upload de arquivos, banco de dados, templates com Jinja2 e organização de projetos em Python.

Durante o desenvolvimento foram utilizados recursos importantes do ecossistema Flask, como:

- Cadastro de usuários
- Login e Logout
- Criptografia de senhas
- Upload de imagens
- Feed de publicações
- Perfil do usuário
- Banco de dados utilizando SQLAlchemy

---

## 🚀 Tecnologias utilizadas

- Python 3
- Flask
- Flask SQLAlchemy
- Flask Login
- Flask WTF
- WTForms
- Flask Bcrypt
- SQLite
- HTML5
- CSS3
- JavaScript
- Jinja2
- Werkzeug

---

## ⚙️ Funcionalidades

- ✅ Cadastro de usuários
- ✅ Login
- ✅ Logout
- ✅ Criptografia de senha com Bcrypt
- ✅ Upload de imagens
- ✅ Perfil do usuário
- ✅ Feed de fotos
- ✅ Armazenamento das imagens
- ✅ Proteção de rotas utilizando Flask-Login

---

## 📂 Estrutura do projeto

```text
Fake-Pinterest/
│
├── fakepinterest/
│   ├── static/
│   │   ├── css/
│   │   ├── fotos_posts/
│   │   └── fotos_sites/
│   │
│   ├── templates/
│   │
│   ├── __init__.py
│   ├── forms.py
│   ├── models.py
│   └── routes.py
│
├── instance/
├── criar_banco.py
├── main.py
└── requirements.txt
```

---

## 💻 Como executar o projeto

### Clone o repositório

```bash
git clone https://github.com/PauloLemoss/Fake-Pinterest.git
```

Entre na pasta

```bash
cd Fake-Pinterest
```

Crie um ambiente virtual

Windows

```bash
python -m venv venv
```

Ative o ambiente

```bash
venv\Scripts\activate
```

Instale as dependências

```bash
pip install -r requirements.txt
```

Crie o banco de dados

```bash
python criar_banco.py
```

Execute a aplicação

```bash
python main.py
```

Depois acesse

```
http://127.0.0.1:5000
```

---

## 🧠 Conceitos praticados

- Desenvolvimento Web com Flask
- Organização de projetos Flask
- SQLAlchemy ORM
- Banco de dados SQLite
- Flask Login
- Flask-WTF
- Validação de formulários
- Upload de arquivos
- Criptografia de senhas
- Templates Jinja2
- HTML, CSS e JavaScript

---

## 🎯 Melhorias futuras

- Curtidas nas fotos
- Comentários
- Pesquisa de usuários
- Pesquisa de imagens
- Edição de perfil
- Exclusão de publicações
- Responsividade completa
- Paginação do feed

## 📸 Demonstração

### Login

![Login](assets/login.jpeg)

### Cadastro

![Cadastro](assets/cadastro.jpeg)

### Perfil

![Perfil](assets/Perfil.jpeg)

### Feed

![Feed](assets/Feed.jpeg)

