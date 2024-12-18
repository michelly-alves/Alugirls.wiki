# Documentação de Arquitetura do AluGirl

## 1. Introdução  

### 1.1. Proposta  
Este documento apresenta a proposta do padrão arquitetural para a plataforma de aluguel de quartos voltada para calouras. O objetivo é oferecer uma estrutura escalável e confiável que atenda às funcionalidades necessárias, promovendo segurança e uma boa experiência para as usuárias.  

### 1.2. Importância  
A escolha de um padrão arquitetural é essencial para garantir escalabilidade, usabilidade, segurança e flexibilidade, como será detalhado a seguir.  

---

## 2. Arquitetura de Microservices  

### 2.1. Estrutura  
O sistema será dividido em pequenos serviços independentes, cada um responsável por uma funcionalidade específica, garantindo modularidade e facilidade de manutenção.  

### 2.2. Serviço de Autenticação  
Responsável pelo gerenciamento de contas de usuárias cadastradas, incluindo autenticação, autorização e controle de permissões de acesso aos recursos do sistema.  

### 2.3. Serviço de Dados  
Gerencia o armazenamento e organização de informações, como:  
- Detalhes de quartos.  
- Perfis de usuárias.  
- Avaliações e preferências pessoais.  

### 2.4. Serviço de Busca e Filtros  
Permite que as usuárias realizem buscas personalizadas com base em:  
- Localização.  
- Faixa de preço.  
- Disponibilidade.  
- Características específicas do quarto.  

---

## 3. Apresentação / Frontend  

### 3.1. Interface do Usuário  
Responsável por proporcionar uma experiência intuitiva e amigável.  

### 3.2. Framework Utilizado  
Uso do **Angular**, um framework moderno que oferece uma base sólida para criação de interfaces interativas. Exemplos incluem:  
- Páginas de cadastro e login.  
- Busca de quartos.  
- Avaliações e perfis de usuárias.  

### 3.3. Foco em UI/UX  
Com atenção ao design de interface e experiência do usuário:  
- **Esquemas de cores acolhedores.**  
- **Layout limpo e acessível.**  
- **Navegação intuitiva**, facilitando o uso, mesmo para quem tem pouca experiência com tecnologia.  

---

## 4. Backend  

### 4.1. Modelo de Desenvolvimento  
Baseado no modelo **MVC (Model-View-Controller)**, que separa responsabilidades entre lógica, dados e apresentação para facilitar a organização e manutenção do sistema.  

### 4.2. Segurança  
Implementação de autenticação e autorização com **JSON**, garantindo:  
- Segurança das informações.  
- Controle de acesso às funcionalidades sensíveis do sistema.  

---

## 5. Banco de Dados  

### 5.1. Planejamento  
Uso de **modelo conceitual** e diagramas UML para mapear entidades como:  
- Quartos.  
- Usuárias.  
- Avaliações.  

### 5.2. Implementação  
- Banco de dados **MySQL**, para armazenamento seguro e eficiente das informações.  
- Criação de tabelas e relacionamentos para modelar eficientemente os dados.  

### 5.3. Principais Entidades  
#### 5.3.1. Usuárias  
Armazena informações pessoais e preferências de cada usuária.  
#### 5.3.2. Quartos  
Contém características como localização, disponibilidade e preço.  

---
