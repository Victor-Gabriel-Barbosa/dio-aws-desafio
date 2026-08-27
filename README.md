# Gerenciamento de Instâncias AWS | Laboratório Prático

## Visão Geral
Este repositório contém a documentação prática e os aprendizados adquiridos no desafio de gerenciamento de instâncias Amazon EC2 (Elastic Compute Cloud), realizado na plataforma **DIO (Digital Innovation One)**. 

O objetivo principal é registrar as etapas de configuração, boas práticas de segurança, tipos de instâncias e métodos de acesso a servidores virtuais na AWS.

---

## Conceitos Chave Explorados

### 1. Tipos de Instâncias EC2
* **Propósito Geral (ex: `t2.micro`, `t3.micro`):** Equilíbrio entre processamento, memória e rede. Ideal para ambientes de teste, desenvolvimento e microsserviços.
* **Otimizadas para Computação (ex: `c5`):** Foco em alto poder de processamento (CPUs de alto desempenho). Indicadas para servidores de jogos, modelagem científica e processamento em lote.
* **Otimizadas para Memória (ex: `r5`):** Processamento de grandes conjuntos de dados em memória. Indicadas para bancos de dados de alta performance e caches em memória (Redis/Memcached).
* **Otimizadas para Armazenamento (ex: `i3`):** Alto desempenho de leitura/escrita local (E/S sequencial). Indicadas para sistemas de arquivos distribuídos e data warehouses.

---

## Passo a Passo Prático

### Etapa 1: Lançamento da Instância
1. **Escolha da AMI (Amazon Machine Image):** Seleção do sistema operacional (Ubuntu Server / Amazon Linux 2023).
2. **Seleção do Tipo de Instância:** Escolha da `t2.micro` (elegível para o nível gratuito/Free Tier).
3. **Pares de Chaves (Key Pairs):** Criação/seleção da chave `.pem` (ou `.ppk` para PuTTY) para autenticação SSH segura.

### Etapa 2: Configuração de Rede e Segurança
* **VPC & Subnet:** Alocação da instância dentro de uma Virtual Private Cloud.
* **Security Groups (Firewall Virtual):**
  * Liberada a porta `22` (SSH) apenas para o meu IP atual (boas práticas de menor privilégio).
  * Liberada a porta `80` (HTTP) para tráfego web público.

---

## Arquitetura de Referência

O diagrama abaixo ilustra a arquitetura conceitual proposta para o ecossistema do laboratório, demonstrando a interação entre processamento, armazenamento e banco de dados na AWS:

<p align="center">
  <img src="images/arquitetur-ec2-ebs.drawio.png" alt="Arquitetura de Referência EC2, EBS e RDS" width="700">
</p>

**Visão Geral do Fluxo Proposto:**
* **Envio e Origem:** O usuário (*Actor*) envia os dados para um volume de armazenamento de origem (**Amazon EBS**).
* **Processamento:** A instância **Amazon EC2** atua como camada de processamento central.
* **Persistência:** O fluxo prevê o direcionamento dos dados processados para um volume **EBS de destino** e a integração com banco de dados relacional via **Amazon RDS**.

---

## Automação de Provisionamento no IAM (AWS CLI)

Durante o laboratório, foi executada a automação de criação de usuários no AWS IAM em lote. O script em Shell (`scriptIAM.sh`) foi **disponibilizado pelo professor** e executado localmente utilizando o **AWS CLI** e um arquivo de dados (`usuarios.csv`).

### O que o Script Faz
* **Tratamento de Arquivos:** Valida a existência do arquivo e converte a codificação para o formato Unix via `dos2unix`.
* **Criação de Usuários:** Executa `aws iam create-user` para registrar o usuário no IAM.
* **Política de Senhas:** Define uma senha temporária e exige a redefinição no primeiro login (`aws iam create-login-profile --password-reset-required`).
* **Associação a Grupos:** Adiciona o usuário automaticamente ao grupo correspondente (`aws iam add-user-to-group`).

### Execução Realizada no Terminal Local
```bash
bash scriptIAM.sh usuarios.csv
```

---

## Links Úteis

* [Documentação Oficial do Amazon EC2](https://docs.aws.amazon.com/ec2/) — Guia completo de usuário, referência de API e tutoriais da AWS.
* [Tipos de Instâncias AWS EC2](https://aws.amazon.com/pt/ec2/instance-types/) — Detalhamento técnico, especificações de hardware e casos de uso de cada família de instâncias.
* [AWS EC2 Pricing & Free Tier](https://aws.amazon.com/pt/free/) — Informações sobre elegibilidade do nível gratuito e modelos de cobrança.
* [Calculadora de preços da AWS](https://calculator.aws/#/) - Ferramenta para estimar e simular custos de serviços e instâncias AWS.
* [Documentação da AWS CLI](https://docs.aws.amazon.com/cli/) — Guia de instalação, configuração de credenciais e referência de comandos de linha de comando.
* [Boas Práticas de Segurança no AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) — Diretrizes oficiais para gestão de identidades, acesso e princípio do menor privilégio.
* [Plataforma DIO (Digital Innovation One)](https://www.dio.me/) — Plataforma de aprendizado onde o laboratório prático foi realizado.

---

## Agradecimentos

Projeto desenvolvido como parte do laboratório prático de **Gerenciamento de Instâncias AWS**, oferecido pela **[DIO (Digital Innovation One)](https://www.dio.me/)**. 

Agradecimentos à equipe e instrutores da plataforma pelo conteúdo didático, materiais e desafios que serviram de base para o desenvolvimento e documentação deste repositório.
