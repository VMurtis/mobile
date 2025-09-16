# 📱 Sistema de Marcação de Consultas Médicas

Um aplicativo móvel desenvolvido em React Native com Expo para gerenciamento de consultas médicas, permitindo que pacientes agendem consultas com médicos e que profissionais de saúde gerenciem seus horários.

## 👥 Autores

- **Gustavo Bispo Cordeiro** - RM558515

## 🚀 Tecnologias Utilizadas

- **React Native** - Framework para desenvolvimento mobile
- **Expo** - Plataforma para desenvolvimento React Native
- **TypeScript** - Linguagem de programação tipada
- **React Navigation** - Navegação entre telas
- **Styled Components** - Estilização de componentes
- **AsyncStorage** - Armazenamento local de dados
- **React Native Elements** - Biblioteca de componentes UI

## 📋 Funcionalidades

### Para Pacientes
- ✅ Cadastro e login de usuários
- ✅ Visualização de médicos disponíveis
- ✅ Agendamento de consultas
- ✅ Visualização de consultas agendadas
- ✅ Edição e cancelamento de consultas
- ✅ Notificações de consultas

### Para Médicos
- ✅ Dashboard personalizado
- ✅ Visualização de consultas agendadas
- ✅ Gerenciamento de horários disponíveis
- ✅ Perfil profissional

### Para Administradores
- ✅ Dashboard administrativo
- ✅ Gerenciamento de usuários
- ✅ Estatísticas do sistema
- ✅ Configurações gerais

## 🏗️ Estrutura do Projeto

```
src/
├── components/          # Componentes reutilizáveis
│   ├── AppointmentCard.tsx
│   ├── AppointmentForm.tsx
│   ├── Button.tsx
│   ├── DoctorList.tsx
│   ├── Header.tsx
│   ├── Input.tsx
│   └── ...
├── contexts/           # Contextos React
│   └── AuthContext.tsx
├── navigation/         # Configuração de navegação
│   └── AppNavigator.tsx
├── screens/           # Telas do aplicativo
│   ├── HomeScreen.tsx
│   ├── LoginScreen.tsx
│   ├── RegisterScreen.tsx
│   ├── CreateAppointmentScreen.tsx
│   └── ...
├── services/          # Serviços e APIs
│   ├── auth.ts
│   ├── storage.ts
│   └── ...
├── styles/           # Estilos globais
│   ├── globalStyles.ts
│   └── theme.ts
└── types/            # Definições de tipos TypeScript
    ├── appointments.ts
    ├── auth.ts
    └── ...
```

## 🛠️ Instalação e Configuração

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn
- Expo CLI
- Android Studio (para desenvolvimento Android)
- Xcode (para desenvolvimento iOS - apenas macOS)

### Passos para Instalação

1. **Clone o repositório**
   ```bash
   git clone [URL_DO_REPOSITORIO]
   cd marcacaoDeConsultasMedicas
   ```

2. **Instale as dependências**
   ```bash
   npm install
   # ou
   yarn install
   ```

3. **Inicie o projeto**
   ```bash
   npm start
   # ou
   yarn start
   ```

4. **Execute no dispositivo/emulador**
   - Pressione `a` para abrir no Android
   - Pressione `i` para abrir no iOS
   - Pressione `w` para abrir no navegador web

## 📱 Como Usar

### Primeiro Acesso
1. Abra o aplicativo
2. Clique em "Registrar" para criar uma nova conta
3. Preencha seus dados pessoais
4. Escolha seu tipo de usuário (Paciente, Médico ou Administrador)

### Agendando uma Consulta (Pacientes)
1. Faça login na sua conta
2. Na tela inicial, clique em "Nova Consulta"
3. Selecione um médico da lista
4. Escolha uma data e horário disponível
5. Adicione uma descrição da consulta
6. Confirme o agendamento

### Gerenciando Consultas (Médicos)
1. Faça login como médico
2. Acesse o dashboard médico
3. Visualize consultas agendadas
4. Gerencie horários disponíveis
5. Atualize status das consultas

## 🎨 Interface do Usuário

O aplicativo possui uma interface moderna e intuitiva com:
- Design responsivo
- Tema personalizável
- Navegação intuitiva
- Componentes reutilizáveis
- Feedback visual para ações do usuário

## 🔧 Configurações

### Variáveis de Ambiente
Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
API_URL=sua_url_da_api
STORAGE_KEY=chave_do_storage
```

### Personalização de Tema
Edite o arquivo `src/styles/theme.ts` para personalizar cores, fontes e outros estilos do aplicativo.

## 📊 Funcionalidades Técnicas

- **Autenticação**: Sistema de login/registro com diferentes perfis
- **Armazenamento Local**: Dados persistidos usando AsyncStorage
- **Navegação**: Sistema de navegação com tabs e stack
- **Tipagem**: TypeScript para maior segurança de código
- **Componentização**: Arquitetura baseada em componentes reutilizáveis

## 🚀 Deploy

### Para Produção
1. Configure as variáveis de ambiente
2. Execute o build de produção:
   ```bash
   expo build:android
   expo build:ios
   ```

### Para Desenvolvimento
```bash
expo start --dev-client
```

## 🤝 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença 0BSD. Veja o arquivo `LICENSE` para mais detalhes.

## 📞 Suporte

Para suporte e dúvidas, entre em contato com:
- Gustavo Bispo Cordeiro (RM558515)
- Vinicius Murtinho Vicente (RM551151)

## 🔄 Versão

- **Versão Atual**: 1.0.0
- **Última Atualização**: Dezembro 2024

---


