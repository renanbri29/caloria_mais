# Caloria+

**Caloria+** é um aplicativo de acompanhamento nutricional desenvolvido com Flutter e Supabase. Seu objetivo é ajudar o usuário a monitorar sua alimentação diariamente, acompanhar o consumo de calorias e macronutrientes e organizar suas refeições de maneira simples e intuitiva.

O aplicativo permite registrar alimentos, montar pratos personalizados, definir metas diárias e consultar o histórico alimentar. Os dados são associados à conta do usuário e armazenados na nuvem por meio do Supabase.

---

## ✨ Funcionalidades

### 🔐 Autenticação e conta de usuário
- Cadastro de usuários com nome, e-mail e senha.
- Login utilizando e-mail e senha.
- Validação dos campos de cadastro.
- Confirmação de e-mail, quando habilitada no Supabase.
- Sessão de usuário gerenciada pelo Supabase Auth.
- Dados individuais associados à conta autenticada.
- Opção de sair da conta.

### 📊 Dashboard
- Resumo diário do consumo de calorias.
- Exibição da meta diária de calorias.
- Indicador visual de progresso da meta.
- Cálculo de calorias restantes ou excedidas.
- Acompanhamento dos macronutrientes:
  - Proteínas.
  - Carboidratos.
  - Gorduras.
- Resumo individual das refeições do dia.
- Saudação personalizada com o nome do usuário.
- Atualização dos indicadores conforme os registros são modificados.
<img width="200" height="433" alt="Captura de tela 2026-11-27 190155" src="https://github.com/user-attachments/assets/2587fe49-ce72-471a-958e-fe7aa4eccf39" />

### 🍽️ Registro de refeições
O aplicativo permite organizar os alimentos em quatro refeições:

- Café da manhã.
- Almoço.
- Lanche da tarde.
- Jantar.
<img width="205" height="433" alt="Captura de tela 2026-11-27 190329" src="https://github.com/user-attachments/assets/b161ec03-17cf-4dd9-99db-6db7ac8801bc" />

Em cada refeição é possível:
- Adicionar alimentos.
- Informar a quantidade consumida em gramas.
- Visualizar calorias e macronutrientes calculados proporcionalmente.
- Consultar o total nutricional da refeição.
- Editar a quantidade de um alimento registrado.
- Remover alimentos da refeição.

### 🔎 Catálogo de alimentos
- Catálogo de alimentos carregado a partir de um arquivo JSON.
- Organização por categorias.
- Pesquisa de alimentos pelo nome.
- Exibição de informações nutricionais por 100 gramas.
- Cálculo automático dos valores nutricionais conforme a quantidade selecionada.
<img width="200" height="426" alt="Captura de tela 2026-11-27 190624" src="https://github.com/user-attachments/assets/beb49cb3-377a-432d-803d-01d88988bc16" />

### ✍️ Registro manual de alimentos
- Cadastro de alimentos que não estão disponíveis no catálogo.
- Inserção de nome e quantidade.
- Registro de calorias, proteínas, carboidratos e gorduras.
- Cálculo automático de calorias com base nos macronutrientes.
- Possibilidade de informar manualmente o valor calórico.
- Salvamento dos alimentos personalizados para reutilização.
<img width="200" height="433" alt="image" src="https://github.com/user-attachments/assets/c4eaa642-d8d4-4cd9-af3d-77a0bfb2ef07" />

### 🥪 Montagem de pratos personalizados
- Criação de pratos com nomes personalizados.
- Seleção de alimentos do catálogo como ingredientes.
- Definição da quantidade de cada ingrediente em gramas.
- Cálculo automático do peso total do prato.
- Cálculo dos valores nutricionais totais.
- Salvamento de pratos para utilização posterior.
- Adição de pratos salvos diretamente às refeições.
<img width="200" height="433" alt="image" src="https://github.com/user-attachments/assets/518e4b4d-23a6-4238-ac81-a9032493db8b" />

### 📅 Histórico alimentar
- Calendário para selecionar datas anteriores.
- Consulta dos registros de cada dia.
- Resumo das calorias consumidas na data selecionada.
- Comparação entre consumo e meta diária.
- Organização dos registros por refeição.
- Exibição dos alimentos e pratos registrados.
- Consulta dos valores calóricos de cada refeição.
<img width="200" height="433" alt="image" src="https://github.com/user-attachments/assets/2f0225b5-9ca5-49f0-b40c-b8414bded36f" />


### ☁️ Integração com Supabase
- Armazenamento dos dados na nuvem.
- Autenticação de usuários com Supabase Auth.
- Persistência da meta diária de calorias.
- Armazenamento de alimentos personalizados.
- Armazenamento de pratos e seus ingredientes.
- Persistência dos registros de refeições.
- Recuperação dos dados ao iniciar o aplicativo.
- Separação dos dados por usuário utilizando políticas de segurança (RLS).

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Flutter | Desenvolvimento da interface do aplicativo |
| Dart | Linguagem de programação |
| Supabase | Backend e armazenamento de dados |
| PostgreSQL | Banco de dados relacional |
| Supabase Auth | Autenticação e gerenciamento de usuários |
| JSON | Armazenamento local do catálogo de alimentos |

---

## 🗄️ Banco de dados

O projeto utiliza o Supabase com PostgreSQL.

Principais tabelas utilizadas:

- `profiles` — informações do perfil dos usuários.
- `user_goals` — metas nutricionais individuais.
- `foods` — catálogo e alimentos personalizados.
- `meals` — refeições registradas por data e usuário.
- `meal_items` — alimentos e pratos associados às refeições.
- `dishes` — pratos personalizados.
- `dish_items` — ingredientes utilizados na composição dos pratos.

As políticas de Row Level Security (RLS) são utilizadas para restringir o acesso aos dados de cada usuário.

---

## 🚀 Como executar o projeto

### Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) ou outra IDE compatível.
- Uma conta e um projeto configurado no [Supabase](https://supabase.com/).

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/Caloria-Plus.git
```

### 2. Entre na pasta do projeto

```bash
cd Caloria-Plus
```

### 3. Instale as dependências

```bash
flutter pub get
```

### 4. Configure o Supabase

Crie um projeto no Supabase e configure as tabelas, relacionamentos e políticas RLS utilizadas pelo aplicativo.

Obtenha as seguintes informações no painel do projeto:

- Project URL
- Publishable Key (ou chave anon legada, conforme a configuração do projeto)

### 5. Execute o aplicativo

Utilize o comando abaixo, substituindo os valores pelas credenciais do seu projeto:

```bash
flutter run --dart-define=SUPABASE_URL=https://qtauqbwngrxykjgvghjp.supabase.co --dart-define=SUPABASE_ANON_KEY=sb_publishable_-H29cGg1MmuBaxmcixluFQ_e8aaHUym
```

**Importante:** nunca disponibilize chaves `service_role` ou outros segredos administrativos no aplicativo ou no repositório público.

---

## 📁 Estrutura principal do projeto

```text
Caloria-Plus/
│
├── assets/
│   └── data/
│       └── alimentos.json
│
├── lib/
│   └── main.dart
│
├── android/
├── ios/
├── web/
├── windows/
│
├── pubspec.yaml
└── README.md
```

---

## 🎯 Objetivo do projeto

O Caloria+ foi desenvolvido com o propósito de oferecer uma ferramenta prática para o acompanhamento da alimentação, reunindo controle calórico, monitoramento de macronutrientes, organização de refeições e criação de pratos personalizados em um único aplicativo.

O projeto também representa uma oportunidade de aplicar conhecimentos de desenvolvimento mobile, programação com Dart, integração com APIs, autenticação e modelagem de bancos de dados relacionais.

---

## 📌 Status do projeto

<em>Em desenvolvimento contínuo.</em>

Novas funcionalidades, melhorias de interface e otimizações poderão ser adicionadas conforme a evolução do projeto.

---

**Desenvolvido com Flutter 💚**
