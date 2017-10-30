# 1. Caso de Uso 01

## 1.1 Descrição

| Nome | Descrição UC | Atores |
|:----:|:------------:|:------:|
| login | Usuário entra na aplicação a partir de sua conta previamente cadastrada | Usuário |

## 1.2 Condições

### 1.2.1 Pré Condições

#### 1.2.1.1 Pré Condição 01 - Possuir conta na aplicação
- Para ser possível entrar na conta, o usuário deve ter se cadastrado e ter ativado a conta préviamente.

## 1.3 Fluxos de Evento

### 1.3.1 Fluxo Básico

- Usuário entra na aplicação.
- Na tela inicial, o sistema apresenta o formulário de login.
- O usuário digita seu login, senha e submete o formulário.
- O usuário entra na aplicação.

### 1.3.2 Fluxos Alternativos

#### 1.3.2.1 [FA01] – Esqueci Minha Senha 

- No passo 3 do Fluxo Básico, o usuário percebe que esqueceu a senha.
- O usuário utiliza o botão “esqueci minha senha”.
- O usuário é redirecionado para o site do Spotify
- O usuário no formulário apresentado no site digita o nome de usuário ou o endereço de email cadastrado e submete o formulário..
- O sistema envia um email com um link para redefinição da senha.
- O usuário acessa o link e redefine a senha.
- O usuário volta ao passo 3 do Fluxo Básico.

### 1.3.3 Fluxos de Exceção
Não há.

## 1.4 Regras de Negócio
Não há.

## 1.5 Requisitos Especiais
Não há.

# 2. Caso de Uso 02

## 2.1 Descrição
			
| Nome | Descrição UC | Atores |
|:----:|:------------:|:------:|			
| Buscar música | Interação entre usuário e o sistema no qual o usuário procura uma música dentro da aplicação para escutar | Usuário |
		
## 2.2 Condições

### 2.2.1 Pré Condições

#### 2.2.1.1 Pré Condição 01 - Música disponível offline ou conexão com Internet

Para ser possível do usuário procurar a música que deseja escutar é necessário que seu dispositivo possua conexão ativa com a internet ou, no caso de possuir uma conta Premium, ter a música baixada previamente no dispositivo.

#### 2.2.1.2 Pré Condição 02 - Usuário Deve Estar Logado

Para ser possível do usuário entrar na aplicação, ele deve primeiro estar logado em uma conta válida.

### 2.2.2 Pós Condições

#### 2.2.2.1 Pós Condição 01 - Encontra a Música
O usuário encontra a música que procurava.

## 2.3 Fluxos de Evento

### 2.3.1 Fluxo Básico
- O usuário entra na aplicação.
- O usuário acessa o menu de busca.
- O usuário digita no campo de busca o nome da música que está procurando.
- O sistema coleta resultados relevantes à partir da pesquisa realizada.
- O usuário vê	os resultados e vê se o que ele procura está na lista de resultados.

### 2.3.2 Fluxos Alternativos

#### 2.3.2.1 [FA01] – Resultado Não Encontrado 		 			 		
- No passo 4 do fluxo principal, o sistema não encontra nenhum resultado.
- O sistema exibe a mensagem: “Nenhum resultado encontrado”.
- Caso de uso encerrado.	 	 	

#### 2.3.2.2 [FA02] – Música Disponível Offline
- No passo 4 do fluxo principal, o sistema realiza a busca no armazenamento.

### 2.3.3 Fluxos de Exceção

#### 2.3.3.1 [FE01] – Sem Conexão com Internet

- No passo 4 do fluxo principal, o usuário perde o acesso com a internet.
- O sistema retorna a mensagem “Você está desconectado”.
- Caso o usuário possua músicas disponíveis offline, seguir para [FA02].

## 2.4 Regras de Negócio

### 2.4.1 [RN01] Conta Premium	
Conta paga em que o usuário ganha acesso à certas funcionalidades específicas, como o download de músicas.

### 2.4.2 [RN02] Conta Free
Conta gratuita em que os usuários possuem conta com algumas limitações.	

## 2.5 Requisitos Especiais
Não há.

# 3. Caso de Uso 03

## 3.1 Descrição

| Nome | Descrição UC | Atores |
|:----:|:------------:|:------:|
| Ouvir rádio | O usuário pode escolher um estilo musical e a aplicação, com base no gosto do usuário, escolhe músicas para serem ouvidas | Usuário |

## 3.2 Condições

### 3.2.1 Pré Condições

#### 3.2.1.1 Pré Condição 01 - Conexão com Internet
É necessário que seu dispositivo possua conexão ativa com a internet.

#### 3.2.1.2 Pré Condição 02 - Usuário deve estar logado
Para ser possível do usuário entrar na aplicação, ele deve primeiro estar logado em uma conta válida.

## 3.3 Fluxos de Evento

### 3.3.1 Fluxo Básico	 	 	
- O usuário seleciona a opção rádio no menu principal do dispositivo.
- O usuário seleciona uma rádio.
- O usuário começa a ouvir as músicas.

### 3.3.2 Fluxos Alternativos

#### 3.3.2.1 [FA01] – Buscar rádio
- No passo 2 do fluxo básico, o usuário não encontra a rádio que desejava.
- O usuário digita o nome da rádio que procura.
- A aplicação mostra os resultados de acordo com o que foi pesquisado e com o perfil do usuário.
		 	 
### 3.3.3 Fluxos de Exceção

#### 3.3.3.1 [FE01] – Falha de conexão
Em qualquer passo do fluxo básico em que o usuário perca sua conexão com a internet um aviso será mostrado em tela para que o usuário refaça sua conexão.

## 3.4 Regras de Negócio

### 3.4.1 [RN01] Conta Premium	
Conta paga em que o usuário ganha acesso à certas funcionalidades específicas, como passar ou voltar músicas.

### 3.4.2 [RN02] Conta Free
Conta gratuita em que os usuários possuem conta com algumas limitações.	

## 3.5 Requisitos Especiais
Não há.

# 4. Caso de Uso 04

## 4.1 Descrição

| Nome | Descrição UC | Atores |
|:----:|:------------:|:------:|
| Compartilhar música | Um usuário deseja compartilhar uma música com outro usuário |Usuário que compartilha música e usuário que recebe o compartilhamento |

## 4.2 Condições

### 4.2.1 Pré Condições

#### 4.2.1.1 Pré Condição 01 - Usuário deve estar logado
Para ser possível do usuário entrar na aplicação, ele deve primeiro estar logado em uma conta válida.

### 4.2.2 Pós Condições

#### 4.2.2.1 Pós Condição 01 - Possuir conta em redes sociais compatíveis.
Para poder usufruir da integração do Spotify com algumas redes sociais o usuário deve possuir acesso às redes em que ele escolher compartilhar a música.

## 4.3 Fluxos de Evento

### 4.3.1 Fluxo Básico
- O usuário seleciona uma música em algum lugar na aplicação.
- O usuário seleciona a opção compartilhar na música escolhida.
- O usuário escolhe como irá compartilhar a música.

### 4.3.2 Fluxos Alternativos

#### 4.3.2.1 [FA01] – Escolher modo de compartilhar
- No passo 3 do fluxo básico o usuário poderá escolher o Facebook para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher o Facebook Messenger para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher o Twitter para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher o Telegram para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher o Skype para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher o Tumblr para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher gerar um código HTML para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher copiar o código URI para a área de transferência do dispositivo para poder compartilhar sua música.
- No passo 3 do fluxo básico o usuário poderá escolher copiar o código URL para a área de transferência do dispositivo para poder compartilhar sua música.
		 	
### 4.3.3 Fluxos de Exceção
Não há.

## 4.4 Regras de Negócio
Não há.

## 4.5 Requisitos Especiais
Não há.

# 5. Caso de Uso 05

## 5.1 Descrição

| Nome | Descrição UC | Atores |
|:----:|:------------:|:------:|
| Usar playlist | O usuário pode escolher uma playlist dentre várias | Usuário |

## 5.2 Condições

### 5.2.1 Pré Condições

#### 5.2.1.1 Pré Condição 01 - Usuário deve estar logado
Para ser possível do usuário entrar na aplicação, ele deve primeiro estar logado em uma conta válida.

## 5.3 Fluxos de Evento

### 5.3.1 Fluxo Básico	 	 	
- O usuário seleciona a opção Sua Biblioteca.
- O usuário seleciona a opção Playlists.
- O usuário abre a playlist selecionada.
- O usuário seleciona uma música.
- O usuário começa a ouvir as músicas da playlist.

### 5.3.2 Fluxos Alternativos

#### 5.3.2.1 [FA01] – Compartilhar playlist
- No passo 4 do fluxo básico, o usuário seleciona a opção de compartilhar a playlist.

#### 5.3.2.1 [FA01] – Tornar playlist colaborativa
- No passo 4 do fluxo básico, o usuário seleciona a opção de tornar playlist colaborativa.

#### 5.3.2.1 [FA01] – Tornar playlist secreta
- No passo 4 do fluxo básico, o usuário seleciona a opção de tornar playlist secreta.

		 	 
### 5.3.3 Fluxos de Exceção

#### 5.3.3.1 [FE01] – Falha de conexão
- Em qualquer passo do fluxo básico em que o usuário perca sua conexão com a internet um aviso será mostrado em tela para que o usuário refaça sua conexão a não ser que o usuário possua a playlist baixada em seu dispositivo.

## 5.4 Regras de Negócio

### 5.4.1 [RN01] Conta Premium	
Conta paga em que o usuário ganha acesso a uma funcionalidade específica, baixar a playlist.

### 5.4.2 [RN02] Conta Free
Conta gratuita em que os usuários possuem conta com algumas limitações.	

## 5.5 Requisitos Especiais
Não há.
