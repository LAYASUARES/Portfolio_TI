# Portfolio_TI

# Projetos

Índice dos projetos técnicos reunidos neste portfólio.

| Projeto | Descrição | Tecnologias | Repositório |
| :--- | :--- | :--- | :--- |
| **API_Creation** | API desenvolvida para... *(descreva em uma linha)* | Python, ... | [Acessar repositório](https://github.com/LAYASUARES/API_Creation) |

---

## Como adicionar e clonar projetos (Submodules)

Para clonar este portfólio já baixando todos os submódulos:
```bash
git clone --recurse-submodules [https://github.com/LAYASUARES/portfolio_Ti.git](https://github.com/LAYASUARES/portfolio_Ti.git)
```

Para adicionar um novo projeto existente no GitHub como submódulo:
```bash
git submodule add [https://github.com/LAYASUARES/NOME_DO_REPO.git](https://github.com/LAYASUARES/NOME_DO_REPO.git) projetos/NOME_DO_REPO
git commit -m "Adiciona NOME_DO_REPO como submodule"
git push
```

---

## Padrão de Documentação (Template para cada projeto)

Para manter o portfólio organizado, **cada projeto deve ter sua própria pasta com um `README.md`** seguindo a estrutura abaixo:

### 1. Objetivo
Descreva de forma clara e direta qual problema o projeto resolve ou o que foi implementado/testado.

### 2. Equipamentos e Ferramentas
Liste o ambiente utilizado (hardware, roteadores/switches, VMs, sistemas operacionais, linguagens, bibliotecas ou simuladores).

### 3. Passo a Passo
Explique em ordem lógica como o ambiente foi montado, configurado ou desenvolvido.

### 4. Comandos / Código
Inclua os principais comandos de terminal, configurações de rede ou trechos de código relevantes (usando blocos de código).

### 5. Prints ou Fotos
Adicione evidências do funcionamento (topologia, testes de ping/conectividade, saída do terminal, interface ou foto da bancada).

### 6. O que aprendi
Resuma os principais aprendizados, dificuldades encontradas durante a execução e como elas foram resolvidas.
