# Forward From
| Requisitos | Rich Picture | Argumentação | Cenários e Léxicos | Diagrama UC | Especificação UC  | Especificação Suplementar | iStar | NFR Framework |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
<<<<<<< HEAD
| Compartilhar playlist | :ok: | - | :ok: | :x: | :ok: | :x: | :x: | :x: |
| Buscar música | :ok: | :ok: | :ok: | :x: | :ok: | :ok: | :ok: | :ok: |
| Usabilidade do Spotify | :ok: | :ok: | :x: | :x: | :x: | :ok: | :ok: | :ok: |
| Ouvir rádio | :ok: | - | :ok: | :x: | :ok: | :ok: | :ok: | :ok: |
| Manter Integridade de propriedade intelectual | :ok: | - | :x: | :x: | :x: | :x: | :x: | :ok: |
| Compartilhar música | :ok: | - | :ok: | :x: | :ok: | :x: | :ok: | :ok: |
| Ouvir playlist | :x: | - | :ok: | :x: | :ok: | :x: | :x: | :ok: |
| Escolher qualidade de transmissão | :x: | - | :ok: | :x: | :x: | :x: | :x: | :ok: |
=======
| Compartilhar playlist | :ok: | - | :check: | :x: | :check: | :x: | :x: | :x: |
| Buscar música | :check: | :check: | :check: | :x: | :check: | :check: | :check: | :check: |
| Usabilidade do Spotify | :check: | :check: | :x: | :x: | :x: | :check: | :check: | :check: |
| Ouvir rádio | :check: | - | :check: | :x: | :check: | :check: | :check: | :check: |
| Manter Integridade de propriedade intelectual | :check: | - | :x: | :x: | :x: | :x: | :x: | :check: |
| Compartilhar música | :check: | - | :check: | :x: | :check: | :x: | :check: | :check: |
| Ouvir playlist | :x: | - | :check: | :x: | :check: | :x: | :x: | :check: |
| Escolher qualidade de transmissão | :x: | - | :check: | :x: | :x: | :x: | :x: | :check: |
>>>>>>> 01af0d696e5478a09d9119f6a272c1b79ba0b620
| Ouvir músicas salvas | - | - | - | - | - | - | - | - |
| Ouvir álbuns | :ok: | - | :ok: | :x: | :x: | :x: | :ok: | :ok: |
| Ouvir artista | :ok: | - | :ok: | :x: |   | :ok: | :x: | :x: |

# Backward From
| Cód. | Nome | Descrição | Critérios de Aceitação | Tipo | Quem solicitou | Documento fonte | Versão |
| --- | ---- | ------------------ | --- | --- | --- | --- | --- |
| 1 | Compartilhar playlist | Um usuário compartilha com outro usuário um conjunto de músicas | <ul><li>O usuário clica no botão &quot;Sua Biblioteca&quot;. </li><li>O usuário clica no botão &quot; Músicas&quot; </li><li>O usuário escolhe a música e seleciona a opção &quot; Compartilhar&quot; </li><li>O usuário escolhe um aplicativo para compartilhar</li><li>O usuário escolhe um usuário e compartilha a música</li></ul> | Funcional | Usuário | Backlog do produto | 1.0 |
| 2 | Buscar música | Interação entre usuário e o sistema no qual o usuário procura uma música dentro da aplicação para escutar | <li>O usuário entra na aplicação.</li><li>O usuário acessa o menu de busca.</li><li>O usuário digita no campo de busca o nome da música que está procurando.</li><li>O sistema coleta resultados relevantes à partir da pesquisa realizada.</li><li>O usuário vê os resultados e vê se o que ele procura está na lista de resultados. | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 3 | Usabilidade do Spotify | Sinônimo de facilidade de uso. O sistema deve ser fácil de usar, o usuário deve ter maior produtividade, aprender mais rápido a usar, memorizar as operações ecometer menos erros. | <li>Acesso com outras redes sociais, </li><li>Compartilhamento, </li><li>Organização</li><li>Manter preferências </li><li>Experiência de usuário</li> | Não funcional | Usuário | NFR | 5.0 |
| 4 | Ouvir rádio | O usuário pode escolher um estilo musical e a aplicação, com base no gosto do usuário, escolhe músicas para serem ouvidas | <li>O usuário seleciona a opção rádio no menu principal do dispositivo.</li><li>O usuário seleciona uma rádio.</li><li>O usuário começa a ouvir as músicas.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 5 | Manter Integridade de propriedade intelectual | O sistema deve oferecer meios para manter os direitos de propriedade intelectual dos produtores de conteúdo | <li>Músicas criptografadas</li> | Não funcional | Produtor de conteúdo | NFR | 5.0 |
| 6 | Compartilhar música | Um usuário deseja compartilhar uma música com outro usuário | <li>O usuário seleciona uma música em algum lugar na aplicação.</li><li>O usuário seleciona a opção compartilhar na música escolhida.</li><li>O usuário escolhe como irá compartilhar a música.</li><li>O usuário seleciona quem vai receber a música compartilhada.</li><li>O compartilhamento é finalizado.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 7 | Organização | O usuário deve ser capaz de organizar suas músicas | <li>Gerenciar artistas</li><li>Gerenciar álbuns</li><li>Gerenciar estações de rádio</li><li>Gerenciar músicas</li><li>Gerenciar playlists</li> | Não funcional | Usuário | NFR | 5.0 |
| 8 | Usar playlist | O usuário pode escolher uma playlist dentre várias | <li>O usuário seleciona a opção Sua Biblioteca.</li><li>O usuário seleciona a opção Playlists.</li><li>O usuário abre a playlist selecionada.</li><li>O usuário seleciona uma música.</li><li>O usuário começa a ouvir as músicas da playlist.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 9 | Escolher qualidade de transmissão | O usuário deve ser capaz de selecionar um tipo de qualidade para suas músicas |   | Funcional | Usuário | Rich picture | 1.0 - visão da aplicação |
| 10 | Ouvir músicas salvas | O usuário pode escolher uma música dentre várias | <li>O usuário seleciona a opção Sua Biblioteca.</li><li>O usuário seleciona a opção Músicas.</li><li>O usuário seleciona uma música.</li><li>O usuário começa a ouvir as músicas salvas.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 11 | Ouvir álbuns | O usuário pode escolher um álbum dentre vários | <li>O usuário seleciona a opção Sua Biblioteca.</li><li>O usuário seleciona a opção Álbuns.</li><li>O usuário seleciona um álbum.</li><li>O usuário seleciona uma música.</li><li>O usuário começa a ouvir as músicas do álbum.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
| 12 | Selecionar artista | O usuário pode escolher um artista dentre vários | <li>O usuário seleciona a opção Sua Biblioteca.</li><li>O usuário seleciona a opção Artistas.</li><li>O usuário seleciona um artista.</li><li>O usuário é redirecionado para a página do artista.</li> | Funcional | Usuário | Especificação dos Casos de Uso | 1.0 |
