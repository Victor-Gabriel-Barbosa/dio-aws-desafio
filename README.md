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
