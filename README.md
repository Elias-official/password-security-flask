<h1 align="center">Password Security — Flask</h1>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&vCenter=true&width=560&lines=Aplicando+Python+e+Flask+em+uma+interface+web;Estudos+de+hashing+e+seguran%C3%A7a+de+senhas" alt="Apresentação animada" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/bcrypt-Hashing-4B8BBE?style=for-the-badge" alt="bcrypt" />
</p>

## Sobre o projeto

Aplicação web experimental construída com Flask para apresentar em uma interface as funcionalidades de estudo de segurança de senhas: avaliação de força, geração e verificação de hash, demonstração de brute force e consulta de vazamentos.

O projeto utiliza rotas Flask, formulários HTML e funções Python para processar as operações.

## Funcionalidades identificadas no código

- Página principal com formulário para selecionar uma operação.
- Geração de senhas aleatórias.
- Avaliação simplificada de força de senha.
- Geração e verificação de hashes com bcrypt.
- Demonstração educacional de brute force.
- Consulta ao serviço Pwned Passwords.

## Tecnologias

- **Python** — lógica da aplicação.
- **Flask** — servidor web e rotas.
- **HTML/CSS** — templates e interface.
- **bcrypt** — hashing e verificação de senhas.
- **requests** — comunicação HTTP.
- **hashlib** — preparação da consulta por faixa de hash.

## Como executar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/Elias-official/password-security-flask.git
   cd password-security-flask
   ```
2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   ```
   No Windows:
   ```powershell
   .venv\Scripts\Activate.ps1
   ```
3. Instale as dependências:
   ```bash
   python -m pip install flask bcrypt requests
   ```
4. Inicie a aplicação:
   ```bash
   python app.py
   ```
5. Acesse o endereço local informado pelo Flask no terminal.

## Cuidados importantes

- O código atual inicia o Flask com modo debug habilitado. Mantenha-o restrito ao ambiente local; não publique esse servidor em produção com debug ativo.
- Não utilize senhas reais durante testes.
- Não versione arquivos que contenham senhas, hashes de usuários ou outros dados privados.
- O projeto é educacional e não deve ser usado como serviço real de autenticação ou armazenamento de credenciais.
- Antes de qualquer deploy, revise validação de entradas, tratamento de erros, configuração de produção e armazenamento de dados.

## Aprendizados

Integração entre Python e Flask, criação de rotas, processamento de formulários, organização em módulos, hashing com bcrypt e comunicação com serviços externos.

## Autor

**Elias Teixeira Santana Junior**  
[GitHub](https://github.com/Elias-official) · [LinkedIn](https://www.linkedin.com/in/elias-junioroficial/)

---
<sub>Projeto de estudos — desenvolvimento web com Python e Flask.</sub>
