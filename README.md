# 🐾 PetJourney

> Aplicativo mobile para acompanhamento contínuo da saúde e bem-estar de pets.

Desenvolvido como parte do **Challenge 2026 — FIAP**, em parceria com a **Clyvo Vet**, com o tema *"Continuidade do cuidado e engajamento na jornada de saúde do pet"*.

---

## 📋 Sobre o Projeto

O PetJourney resolve um problema crítico da medicina veterinária digital: a jornada do pet é **fragmentada e reativa**. Responsáveis só interagem com o ecossistema veterinário em momentos de crise — vacinas, emergências, pós-operatório.

O PetJourney transforma esse modelo ao oferecer uma plataforma mobile que centraliza o histórico do pet, agenda lembretes preventivos e acompanha a evolução de peso — tornando o cuidado contínuo, preventivo e acessível no dia a dia.

---

## 👥 Integrantes do Grupo

| Nome | RM |
|------|----|
|      |563412|
|      |    |
|      |    |
|      |    |
|      |    |

> ⚠️ Preencha os nomes e RMs do grupo antes de entregar.

---

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Uso |
|-----------|--------|-----|
| React Native | 0.81.5 | Framework mobile |
| Expo | ~54.0.33 | Plataforma de desenvolvimento |
| TypeScript | ~5.9.2 | Tipagem estática |
| React Navigation | ^7.x | Navegação entre telas |
| AsyncStorage | 2.2.0 | Persistência local de dados |
| @expo/vector-icons | ^15.0.3 | Ícones (Ionicons) |
| react-native-gesture-handler | ~2.28.0 | Suporte a gestos |
| react-native-reanimated | ~4.1.1 | Animações |
| react-native-swipe-list-view | ^3.2.9 | Lista com swipe para deletar |

---

## 📱 Telas do Aplicativo

O app possui **10 telas** organizadas em dois navegadores:

### Stack Navigator (fluxo principal)
| Tela | Descrição |
|------|-----------|
| **Welcome** | Splash screen com verificação automática de sessão |
| **Login** | Autenticação com e-mail e senha |
| **RegisterTutor** | Cadastro de novo tutor (nome, e-mail, telefone, senha) |
| **PetForm** | Cadastro de pet (nome, espécie, raça, idade, sexo, peso, clínica) |
| **ReminderForm** | Criação de lembrete (título, tipo, data, hora, observação) |
| **Weight** | Registro e histórico de peso do pet |

### Bottom Tabs (área principal)
| Tab | Descrição |
|-----|-----------|
| **Home** | Dashboard com resumo do pet selecionado e próximos lembretes |
| **Meus Pets** | Lista de pets com swipe para deletar e seleção de pet ativo |
| **Agenda** | Lembretes organizados por status (Pendente / Concluído) |
| **Perfil** | Dados do tutor editáveis e opção de logout |

---

## 💾 Persistência de Dados (AsyncStorage)

Todos os dados do app são salvos localmente com `AsyncStorage`. Ao reabrir o app, tudo é restaurado automaticamente:

| Chave | Dado salvo |
|-------|-----------|
| `@petjourney_user` | Conta do tutor (autenticação) |
| `@petjourney_session` | Sessão de login ativa |
| `@petjourney:tutor` | Perfil editável do tutor |
| `@petjourney:pets` | Lista de pets cadastrados |
| `@petjourney:selectedPetId` | ID do pet selecionado atualmente |
| `@petjourney:reminders` | Todos os lembretes com status |
| `@petjourney:weightRecords` | Histórico de registros de peso |

A `WelcomeScreen` verifica a sessão ao abrir o app — se o usuário já estava logado, é redirecionado diretamente para o `MainTabs` sem precisar fazer login novamente.

---

## ⚙️ Como Rodar o Projeto

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão 18 ou superior)
- [Expo CLI](https://docs.expo.dev/get-started/installation/)
- Emulador Android/iOS **ou** o app [Expo Go](https://expo.dev/client) no celular

### Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/<seu-usuario>/PetJourney.git
cd PetJourney

# 2. Instale as dependências
npm install

# 3. Inicie o servidor de desenvolvimento
npx expo start
```

### Executando no dispositivo

- **Android (emulador):** pressione `a` no terminal após `expo start`
- **iOS (simulador):** pressione `i` no terminal após `expo start`
- **Dispositivo físico:** escaneie o QR Code com o app **Expo Go**

> ⚠️ A demonstração em **Expo Web não é válida** para fins de avaliação. Use emulador ou dispositivo físico.

---

## 🗂️ Estrutura do Projeto

```
PetJourney/
├── App.tsx                     # Entrada da aplicação e configuração do Stack Navigator
├── index.ts                    # Entry point do Expo
├── app.json                    # Configurações do Expo
├── package.json
├── tsconfig.json
├── assets/
│   ├── logo.png
│   └── pets/                   # Imagens padrão por espécie (dog, cat, bird, fish...)
└── src/
    ├── components/
    │   ├── AppButton.tsx        # Botão reutilizável (variantes: filled / outline)
    │   ├── AppInput.tsx         # Input reutilizável com suporte a senha
    │   ├── MainTabs.tsx         # Bottom Tab Navigator
    │   ├── PetCard.tsx          # Card de pet na lista
    │   ├── ReminderCard.tsx     # Card de lembrete na agenda
    │   └── TimelineItem.tsx     # Item de linha do tempo na Home
    ├── data/
    │   └── mockData.ts          # Dados mockados usados como fallback inicial
    ├── helpers/
    │   └── petImages.ts         # Helper para selecionar imagem por espécie
    ├── screens/
    │   ├── WelcomeScreen.tsx    # Splash + verificação de sessão
    │   ├── LoginScreen.tsx      # Login
    │   ├── RegisterTutorScreen.tsx  # Cadastro de tutor
    │   ├── PetFormScreen.tsx    # Cadastro de pet
    │   ├── HomeScreen.tsx       # Dashboard principal
    │   ├── PetListScreen.tsx    # Lista de pets (swipe to delete)
    │   ├── AgendaScreen.tsx     # Agenda de lembretes
    │   ├── ProfileScreen.tsx    # Perfil do tutor
    │   ├── ReminderFormScreen.tsx   # Formulário de lembrete
    │   └── WeightScreen.tsx     # Controle de peso
    ├── services/
    │   └── storageService.ts    # Camada de acesso ao AsyncStorage (CRUD completo)
    └── types/
        └── index.ts             # Interfaces TypeScript (Tutor, Pet, Reminder, WeightRecord)
```

---

## 🔗 Links

- **Repositório GitHub:** `https://github.com/<seu-usuario>/PetJourney`
- **Vídeo demonstrativo:** `https://youtu.be/<link-do-video>`

> ⚠️ Substitua os links acima pelos reais antes de entregar.

---

## 📄 Licença

Projeto acadêmico desenvolvido para o Challenge 2026 — FIAP × Clyvo Vet.
