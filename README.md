Modo de Exibição Acessibilidade
Missão Prática | Nível 1 | Mundo 4

Material de orientações para desenvolvimento da missão prática do 1º nível de
conhecimento.

📍 As práticas devem ser feitas individualmente.

RPG0023  - Vamos criar um App!

Objetivos da prática

Configurar o ambiente de desenvolvimento React Native;
Implementar a funcionalidade de entrada de texto em um componente React
Native;I
mplementar um Componente de Lista Dinâmica (ScrollView);
Implementar componentes React Native para exibir informações de forma
dinâmica em listas;
Empregar elementos visuais em um aplicativo React Native.
Entrega e Progresso

As microatividades irão dar suporte para o desenvolvimento da Missão Prática.
Elas têm apoio/gabarito para resolução no próprio documento;
A entrega esperada é a Missão Prática, descrita neste documento após as
Microatividades;
A missão prática progride 5% na entrega e até 5% dependendo da nota
atribuída pelo tutor em sua correção.
👉 Atividades práticas

Vamos criar um App!

Microatividade 1: Configurar o ambiente de
desenvolvimento React Native

- Material necessário para a prática

Editor de texto ou IDE sendo opções sugeridas: Notepad++, Nano Editor, VS
Code;
Navegador Web: Google Chrome, Firefox, MS Edge, Safari ou Opera;
Node.js e npm;
- Procedimentos

Esta atividade tem como objetivo guiar os passos para a configuração do
ambiente de desenvolvimento React Native para a plataforma Windows, MacOS
e Linux, fornecendo-lhes as ferramentas essenciais e orientações para começar
a criar aplicativos móveis com esta tecnologia. A seguir, você terá os passos
necessários para a instalação do Node.JS e do framework React para os três
ambientes.

 

Instalando o React Native no Windows

 

Para instalar o React no Windows, você precisa ter o Node.js e o npm (Node
Package Manager) instalados em seu sistema. Se você ainda não os instalou,
siga estas etapas:
Visite a página de download do Node.js em: https://nodejs.org/en/download/
Faça o download do instalador para o seu sistema Windows utilizando a
versão.
Para instalar o Node.js e o npm, execute o instalador e siga cuidadosamente
as instruções fornecidas.
2. Após a conclusão da instalação, você pode verificar se o Node.js e o npm
estão instalados abrindo um prompt de comando e executando os seguintes
comandos:

 

node -v npm -v

 

Esses comandos devem exibir os números de versão do Node.js e do npm,
respectivamente.

 

3. Agora, para instalar o Create React App globalmente, abra um prompt de
comando e execute o seguinte comando:

 

npm install -g create-react-app

 

Esse comando instala o Create React App em seu sistema, tornando disponível
para uso em qualquer diretório.

 

4. Agora que você tem o Create React App instalado, pode usá-lo para criar um
novo projeto React. Para fazer isso, abra um prompt de comando, vá para o
diretório onde você deseja que o projeto fique e execute o seguinte comando:

 

create-react-app my-app

 

Substitua “my-app” pelo nome desejado para seu projeto. O Create React App
criará um novo diretório com o nome especificado e gerará um novo projeto
React com uma estrutura e configuração de projeto recomendadas.

 

5. Depois que o projeto for criado, vá para o diretório do projeto executando o
seguinte comando no prompt de comando:

 

cd my-app

 

6. Substitua “my-app” pelo nome do diretório do projeto. Agora, inicie o servidor
de desenvolvimento executando o seguinte comando:

 

npm start

Instalando o React Native no macOS

 

1.     Para instalar o O React no macOS, instale o Node.js e o npm. Assim
como no processo de instalação do Windows, você também precisa ter o
Node.js e o npm (Node Package Manager) instalados no sistema macOS. Se
você ainda não os instalou, siga estas etapas:

Visite a página de download do Node.js
Faça o download do instalador do macOS
Após o download, clique no arquivo .pkg na pasta Downloads para executar o
instalador.
Siga as instruções que aparecem na tela, incluindo a aceitação do Contrato de
licença, a seleção do destino para os arquivos instalados e a seleção do
Após a conclusão da instalação, verifique se o Node.js e o npm estão instalados
abrindo um terminal e executando os seguintes comandos:

 

node -v

npm -v

 

Esses comandos devem exibir os números de versão do Node.js e do npm,
respectivamente.

 

Como alternativa, você pode instalar o Node.js e o npm por meio da linha de
comando. Para fazer isso, abra o Terminal e insira:

 

brew install node

Aguarde a conclusão da instalação e, em seguida, verifique sua instalação da
mesma forma que acima, digitando:

 

node -v

 

E depois:

 

npm -v

 

2.     Instale o Create React App em seu macOS seguindo os seguintes
passos:

Primeiro, abra o terminal e crie uma pasta chamada react-app digitando o
seguinte comando: mkdir react-app
Em seguida, navegue até o diretório react-app com este comando: cd react-
app
Para verificar se você está no diretório correto, digite o seguinte comando e
pressione Enter: pwd
Após confirmar que está no diretório correto, você poderá criar um novo
projeto React.
3.     Crie um novo projeto React. Agora que você tem o Create React App
instalado, pode usá-lo para criar um novo projeto React. Digite o comando
abaixo:

 

npx create-react-app my-app

 

4.      Agora, siga para o diretório do projeto e inicie o servidor de
desenvolvimento. Depois que o comando tiver sido executado com êxito,
navegue até o diretório my-app:

 

cd my-app

 

5. Por fim, digite:

 

npm start

 

Após a execução bem-sucedida do comando, seu navegador da web padrão será
aberto.

Instalando o React Native no Linux

 

Para instalar O React no Linux, siga este conjunto de etapas para instalar o
React:
●                    Instale o npm. Faça login no seu servidor como um usuário
sudo e execute o comando:

 

sudo apt install npm

Quando a instalação for concluída, verifique a versão do npm instalada
usando o comando: npm –version
A instalação do npm também instala o Node.js. Confirme a versão do Node
instalada usando o comando: node –version
2.     Instale o utilitário create-react-app, para instalar a ferramenta, execute
o seguinte comando npm:

 

sudo npm -g install create-react-app

 

Depois de instalado, confirme a versão do create-react-app executando:

 

create-react-app –version

 

3.     Crie e inicie seu primeiro aplicativo React, chamado my-app da
seguinte forma:

 

create-react-app my-app

 

Se o aplicativo tiver sido criado com êxito, você receberá uma notificação com os
comandos básicos que poderá executar para começar a gerenciar o aplicativo.
Para executar o aplicativo, navegue até o diretório do aplicativo:

 

cd my-app

 

Em seguida, execute o comando:

 

npm start

 

Você verá um resultado mostrando como acessar o aplicativo no navegador.

Configurações adicionais

 

Além dos passos anteriores, algumas outras ferramentas são necessárias para
que o ambiente esteja completo e você seja capaz de criar seus apps.

 

Instalação do Expo (opcional): Para uma configuração mais rápida e
simplificada, você pode instalar o Expo, uma ferramenta que facilita o
desenvolvimento React Native com uma experiência de desenvolvimento mais
amigável.
Instalação do Android Studio (para desenvolvimento Android): A instalação
do Android Studio é necessária para criar aplicativos React Native para a
plataforma Android. A seguir estão os os passos resumidos para a instalação
do Android Studio:
 

1)     Baixe o Android Studio:

Acesse o site oficial do Android Studio em developer.android.com/studio e clique
no botão "Download" para obter o instalador adequado ao seu sistema
operacional (Windows, macOS ou Linux).

 

2)     Instalação no Windows:

Execute o arquivo de instalação que você baixou.
Siga as instruções do assistente de instalação.
Durante a instalação, você pode escolher as opções padrão ou personalizadas,
dependendo das suas necessidades.
3)     Instalação no macOS:

Arraste o ícone do Android Studio para a pasta "Aplicativos" para instalar.

Abra o Android Studio na pasta "Aplicativos".

 

4)     Configuração Inicial:

Quando você inicia o Android Studio pela primeira vez, ele solicitará que você
configure algumas preferências, como temas, atalhos e plugins. Siga as etapas
conforme apropriado.

 

5)     Instalação do SDK do Android:

Após a configuração inicial, o Android Studio solicitará que você instale o SDK
do Android. Siga as instruções para instalar a versão do SDK Android que você
deseja.

 

6)     Configuração do Emulador (Opcional):

Se você planeja desenvolver para Android e deseja testar seus aplicativos em
um emulador, você pode configurar um emulador Android no Android Studio. Vá
para "AVD Manager" (Gerenciador de Dispositivos Virtuais Android) e siga as
instruções para criar e configurar um dispositivo virtual.

 

7)     Atualizações e Plugins:

O Android Studio pode solicitar atualizações periódicas e sugestões para instalar
plugins. É recomendável manter o Android Studio atualizado e instalar plugins
conforme necessário para o desenvolvimento do seu projeto.

Configuração do Ambiente de Desenvolvimento: Configure as variáveis de
ambiente, como o PATH, e a instalar as dependências específicas do React
Native, como o CLI do React Native e o Watchman.
Instalação do VS code: Caso você precise editar o código do seu app será
necessário o uso de uma IDE como o VS Code. A seguir são apresentados os
passos resumidos para a instalação desta IDE.
Baixe o VS Code: Acesse o site oficial do Visual Studio Code em
code.visualstudio.com e clique no botão "Download" para obter o instalador
apropriado para o seu sistema operacional (Windows, macOS ou Linux).
Instalação no Windows:
Execute o arquivo de instalação que você baixou.
Siga as instruções do assistente de instalação.
Durante a instalação, você pode escolher as opções padrão ou
personalizadas, dependendo das suas necessidades.
Instalação no macOS:
Arraste o ícone do VS Code para a pasta "Aplicativos" para instalar.
Abra o VS Code na pasta "Aplicativos".
Instalação no Linux:
O método de instalação no Linux pode variar dependendo da distribuição
que você está usando. Em muitos sistemas baseados em Debian, você
pode usar o comando dpkg ou apt. Em sistemas baseados no Red Hat,
você pode usar rpm. Consulte a documentação da sua distribuição
específica para obter instruções detalhadas.
Execução do VS Code:
Após a instalação, inicie o Visual Studio Code a partir do menu de
aplicativos (no caso do Windows ou macOS) ou usando um comando de
terminal (no caso do Linux). Você pode simplesmente digitar code no
terminal.
O Visual Studio Code é um ambiente de desenvolvimento muito popular e
amplamente utilizado por desenvolvedores de várias plataformas. A instalação é
geralmente direta e simples de realizar, e o VS Code é conhecido por sua
extensibilidade e suporte a várias linguagens de programação. Certifique-se de
verificar as instruções específicas para o seu sistema operacional, se
necessário.

- Resultados esperados  ✨

Esta atividade permite a instalação do React native, preparando o ambiente para
as primeiras construções básicas para futura criação do aplicativo. Se tudo
correu bem, você deverá ver a logo do React em seu navegador após a
instalação.

Microatividade 2: Implementar a
funcionalidade de entrada de texto em um
componente React Native

Nesta atividade, você irá aprender a implementar a funcionalidade de entrada de
texto em um componente React Native. Você criará um componente que permite
aos usuários inserirem textos e ver a tradução desse texto em forma de emojis
de pizza. Isso envolve o uso do componente TextInput, a manipulação de
eventos de alteração de texto (onChangeText), e a exibição do resultado
traduzido em tempo real. Ao final desta atividade, você terá um componente
React Native funcional que demonstra uma interação de entrada de texto.

 

Material necessário:

Um editor de código, como o Visual Studio Code (VS Code).

Node.js e npm instalados em seu sistema.

 

- Procedimentos

Abra o seu editor de código (por exemplo, VS Code).
Crie um novo projeto React Native ou utilize um projeto existente.
Crie um TextInput para inserir um texto;
A função a ser chamada toda vez que o texto é alterado, é o
onChangeTextprop;
A função a ser chamada quando o texto é enviado, é onSubmitEditingprop.
Por exemplo, digamos que enquanto o usuário digita, você traduz as palavras
dele para um idioma diferente. Neste novo idioma, cada palavra é escrita da
mesma maneira: 🍕. Portanto, a frase "Olá, Bob" seria traduzida como "🍕 🍕 🍕".

O código a seguir realiza essa ação.

 

import React, {useState} from 'react';

import {Text, TextInput, View} from 'react-native';

 

const PizzaTranslator = () => {

  const [text, setText] = useState('');

  return (

    <View style={{padding: 10}}>

      <TextInput

        style={{height: 40}}

        placeholder="Type here to translate!"

        onChangeText={newText => setText(newText)}

        defaultValue={text}

      />

      <Text style={{padding: 10, fontSize: 42}}>

        {text

          .split(' ')

          .map(word => word && '🍕')

          .join(' ')}

      </Text>

    </View>

  );

};

export default PizzaTranslator;

 

- Resultados esperados

Ao seguir esses passos, você terá implementado com sucesso a funcionalidade
de entrada de texto em um componente React Native. O componente permitirá
que o usuário insira texto e o traduzirá para emojis de pizza, similar ao exemplo
fornecido.

Microatividade 3: Implementar um
Componente de Lista Dinâmica (ScrollView)

- Descrição

Nesta atividade, você aprenderá a criar um componente de lista que permitirá
exibir informações de forma dinâmica em um aplicativo React Native. Isso é útil
quando você deseja criar uma lista que pode conter vários tipos de elementos,
como texto e imagens, e que pode ser rolada verticalmente.

 

- Material necessário para a prática

Editor de texto ou IDE sendo opções sugeridas: Notepad++, Nano Editor, VS
Code;
Navegador Web: Google Chrome, Firefox, MS Edge, Safari ou Opera;
- Procedimentos

1. Criando um Componente de Lista dinâmica:

Abra o seu editor de código (por exemplo, VS Code).
Crie um novo arquivo JavaScript (ou JSX) para o seu componente.
Copie e cole o código a seguir para criar um componente de lista que utiliza o
ScrollView para rolagem vertical:
import React from 'react';

import {Image, ScrollView, Text} from 'react-native';

 

const logo = {

  uri: 'https://reactnative.dev/img/tiny_logo.png',

  width: 64,

  height: 64,

};

 

const App = () => (

  <ScrollView>

    <Text style={{fontSize: 96}}>Scroll me plz</Text>

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Text style={{fontSize: 96}}>If you like</Text>

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Text style={{fontSize: 96}}>Scrolling down</Text>

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Text style={{fontSize: 96}}>What's the best</Text>

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Text style={{fontSize: 96}}>Framework around?</Text>

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Image source={logo} />

    <Text style={{fontSize: 80}}>React Native</Text>

  </ScrollView>

);

 

export default App;

 

Este código cria um componente de lista que contém texto e imagens.

- Resultados esperados

Após seguir esses passos, você terá criado um componente React Native que
permite exibir informações de forma dinâmica em uma lista rolável, contendo
elementos heterogêneos, como texto e imagens. Isso é útil para criar interfaces
de usuário mais complexas e interativas em seu aplicativo. A seguir são
apresentadas imagens do resultado após a execução do código.

Microatividade 4: Criando o visualizador
de listas

- Descrição

Como parte desta atividade, vamos criar um componente React Native que
permitirá exibir informações de forma dinâmica em uma lista. Isso é útil quando
você tem um grande conjunto de dados e deseja que apenas os itens visíveis
sejam renderizados para economizar recursos.

 

- Material necessário para a prática

Editor de texto ou IDE sendo opções sugeridas: Notepad++, Nano Editor, VS
Code;
Navegador Web: Google Chrome, Firefox, MS Edge, Safari ou Opera; -
Procedimentos
     Criando uma Lista Simples:Abra o seu editor de código (por exemplo, VS
Code).Crie um novo arquivo JavaScript (ou JSX) para o seu
componente.Copie e cole o código a seguir para criar uma lista simples
usando FlatList (você pode substituir os nomes da lista de acordo com sua
necessidade):
import React from 'react';

import {FlatList, StyleSheet, Text, View} from 'react-native';

 

const styles = StyleSheet.create({

  container: {

    flex: 1,

    paddingTop: 22,

  },

  item: {

    padding: 10,

    fontSize: 18,

    height: 44,

  },

});

 

const FlatListBasics = () => {

  return (

    <View style={styles.container}>

      <FlatList

        data={[

          {key: 'Devin'},

          {key: 'Dan'},

          {key: 'Dominic'},

          {key: 'Jackson'},

          {key: 'James'},

          {key: 'Joel'},

          {key: 'John'},

          {key: 'Jillian'},

          {key: 'Jimmy'},

          {key: 'Julie'},

        ]}

        renderItem={({item}) => <Text style={styles.item}>{item.key}</Text>}

      />

    </View>

  );

};

 

export default FlatListBasics;

 

Este código cria uma lista simples de nomes.

2. Criando uma Lista com Seções:

Se você quiser renderizar uma lista com seções lógicas, talvez com cabeçalhos
de seção, então um SectionList é o caminho a percorrer. Adicione um código
semelhante ao exemplo a seguir para usar SectionList:

import React from 'react';

import {SectionList, StyleSheet, Text, View} from 'react-native';

 

const styles = StyleSheet.create({

  container: {

    flex: 1,

    paddingTop: 22,

  },

  sectionHeader: {

    paddingTop: 2,

    paddingLeft: 10,

    paddingRight: 10,

    paddingBottom: 2,

    fontSize: 14,

    fontWeight: 'bold',

    backgroundColor: 'rgba(247,247,247,1.0)',

  },

  item: {

    padding: 10,

    fontSize: 18,

    height: 44,

  },

});

 

const SectionListBasics = () => {

  return (

    <View style={styles.container}>

      <SectionList

        sections={[

          {title: 'D', data: ['Devin', 'Dan', 'Dominic']},

          {

            title: 'J',

            data: [

              'Jackson',

              'James',

              'Jillian',

              'Jimmy',

              'Joel',

              'John',

              'Julie',

            ],

          },

        ]}

        renderItem={({item}) => <Text style={styles.item}>{item}</Text>}

        renderSectionHeader={({section}) => (

          <Text style={styles.sectionHeader}>{section.title}</Text>

        )}

        keyExtractor={item => `basicListEntry-${item}`}

      />

    </View>

  );

};

 

export default SectionListBasics;

 

Este código cria uma lista com seções lógicas.

- Resultados esperados

Após seguir esses passos, você terá criado um componente React Native que
pode exibir informações de forma dinâmica em uma lista, economizando
recursos ao renderizar apenas os itens visíveis na tela. Você pode personalizar
esses componentes para atender às suas necessidades específicas ao trabalhar
com grandes conjuntos de dados.

 

A seguir você pode verificar a imagem das duas listas criadas nesta atividade.

Criando uma
Lista Simples

Criando uma
Lista com
Seções

- Descrição

Microatividade 5: Empregar imagens, seja
para exibir gráficos, ícones, fotos ou
outros elementos visuais em um
aplicativo React Native

Nesta atividade, você aprenderá a incorporar imagens em um aplicativo React
Native. Imagens são usadas para exibir gráficos, ícones, fotos e outros
elementos visuais em um aplicativo. Vamos seguir alguns passos simples para
realizar esta tarefa.

 

- Material necessário para a prática

Editor de texto ou IDE sendo opções sugeridas: Notepad++, Nano Editor, VS
Code;
Navegador Web: Google Chrome, Firefox, MS Edge, Safari ou Opera;
- Procedimentos

1. Exibindo Imagens de Diferentes Fontes:

Abra o seu editor de código (por exemplo, VS Code).
Crie um novo arquivo JavaScript (ou JSX) para o seu componente.
Copie e cole o código a seguir para exibir imagens de diferentes fontes,
incluindo armazenamento local, rede e um esquema 'data:':
import React from 'react';

import {View, Image, StyleSheet} from 'react-native';

 

const styles = StyleSheet.create({

  container: {

    paddingTop: 50,

  },

  tinyLogo: {

    width: 50,

    height: 50,

  },

  logo: {

    width: 66,

    height: 58,

  },

});

 

const DisplayAnImage = () => {

  return (

    <View style={styles.container}>

      <Image

        style={styles.tinyLogo}

        source={require('@expo/snack-static/react-native-logo.png')}

      />

      <Image

        style={styles.tinyLogo}

        source={{

          uri: 'https://reactnative.dev/img/tiny_logo.png',

        }}

      />

      <Image

        style={styles.logo}

        source={{

          uri: 'data:image/
png;base64,iVBORw0KGgoAAAANSUhEUgAAADMAAAAzCAYAAAA6oTAqAAAAE
XRFWHRTb2Z0d2FyZQBwbmdjcnVzaEB1SfMAAABQSURBVGje7dSxCQBACARB
+2/
ab8BEeQNhFi6WSYzYLYudDQYGBgYGBgYGBgYGBgYGBgZmcvDqYGBgmhivGQ
YGBgYGBgYGBgYGBgYGBgbmQw+P/eMrC5UTVAAAAABJRU5ErkJggg==',

        }}

      />

    </View>

  );

};

 

export default DisplayAnImage;

 

Este código exibe imagens de fontes diferentes.

2. Adicionando Estilos a uma Imagem:

Copie e cole o código a seguir para adicionar estilos a uma imagem:
import React from 'react';

import {View, Image, StyleSheet} from 'react-native';

 

const styles = StyleSheet.create({

  container: {

    paddingTop: 50,

  },

  stretch: {

    width: 50,

    height: 200,

    resizeMode: 'stretch',

  },

});

 

const DisplayAnImageWithStyle = () => {

  return (

    <View style={styles.container}>

      <Image

        style={styles.stretch}

        source={require('@expo/snack-static/react-native-logo.png')}

      />

    </View>

  );

};

 

export default DisplayAnImageWithStyle;

 

Este código adiciona estilos a uma imagem.

 

- Resultados esperados

 

Após seguir esses passos, você terá incorporado imagens em seu aplicativo
React Native e aprendido a aplicar estilos às imagens para personalizá-las de
acordo com suas necessidades. Isso é fundamental para criar interfaces de
usuário interativas e atraentes em seu aplicativo.

A seguir você tem a imagem resultado da primeira parte da atividade.

Imagem7.pngImagem8.png
E a imagem após
a inserção de
estilos

Captura de tela 2024-11-21 102235.jpg
Missão Prática | Vamos criar um App! 💻

Nessa atividade revisaremos tudo o que utilizamos nas micro atividades
anteriores. Além disso, veremos também como o React Native responde a
eventos e qual lógica de manipulação será utilizada neste exercício.

Contextualização

A empresa "Meeting" busca criar um aplicativo móvel eficaz para o cadastro de
fornecedores, com listas e imagens de alta qualidade, economizando recursos e
proporcionando uma excelente experiência ao usuário. A escolha da tecnologia
React Native é crucial para estabelecer uma presença sólida no mercado móvel.
Nesta atividade, você aprenderá os princípios básicos do React Native.

 

Requisitos Funcionais:

Cadastro de Fornecedores: O aplicativo deve permitir o cadastro de
fornecedores, incluindo informações detalhadas, como nome, endereço,
contato e categorias de produtos fornecidos. Essas informações serão
exibidas utilizando componentes como <Text>, <TextInput>, e <Image>.
Listagem de Fornecedores: Deve ser possível visualizar uma lista de
fornecedores cadastrados, com opções de pesquisa e filtragem com base em
critérios como categoria ou localização. A lista de fornecedores será exibida
utilizando componentes como <Text> e <Image>.
Associação de Imagens: O aplicativo deve permitir a associação de imagens
aos perfis dos fornecedores. Os usuários devem poder fazer o upload de
logotipos ou fotos relacionadas ao fornecedor, utilizando o componente
<Image>.
Experiência de Usuário Intuitiva: A interface do aplicativo deve ser intuitiva
e fácil de usar, garantindo que os usuários possam navegar, adicionar e editar
informações de forma eficiente. Isso será alcançado usando componentes
como <Text>, <TextInput>, e <Image>.
Roteiro de prática 📝

- Material necessário para a prática

Editor de texto ou IDE sendo opções sugeridas: Notepad++, Nano Editor, VS
Code;
Navegador Web: Google Chrome, Firefox, MS Edge, Safari ou Opera.
- ProcedimentosVamos passar por alguns componentes que serão necessários
para o desenvolvimento do App para a empresa Meeting

1. Criando um Componente Simples:

Abra o seu editor de código.
Crie um novo arquivo JavaScript (ou JSX) para o seu componente.
Copie e cole o código a seguir para criar um componente que exibe um nome
dentro de um elemento <Text>:
import React from 'react';

import { Text } from 'react-native';

 

const Cat = () => {

  const name = 'Maru';

  return <Text>Hello, I am {name}!</Text>;

};

 

export default Cat;

 

Este código cria um componente React Native simples.

2. Adicionando Elementos ao Componente:

Copie e cole o código a seguir para adicionar um elemento <TextInput> e
alinhá-lo com o <Text> dentro de um <View>:
import React from 'react';

import { Text, TextInput, View } from 'react-native';

 

const Cat = () => {

  return (

    <View>

      <Text>Hello, I am...</Text>

      <TextInput

        style={{

          height: 40,

          borderColor: 'gray',

          borderWidth: 1,

        }}

        defaultValue="Name me!"

      />

    </View>

  );

};

 

export default Cat;

3. Utilizando Props:

Copie e cole o código a seguir para criar um componente que aceita props
(propriedades) e renderiza o nome de acordo com as props:
 

import React from 'react';

import { Text, View } from 'react-native';

 

const Cat = (props) => {

  return (

    <View>

      <Text>Hello, I am {props.name}!</Text>

    </View>

  );

};

 

const Cafe = () => {

  return (

    <View>

      <Cat name="Maru" />

      <Cat name="Jellylorum" />

      <Cat name="Spot" />

    </View>

  );

};

 

export default Cafe;

 

Agora, você aprendeu como passar props para componentes e personalizá-los.

 

4. Utilizando Imagens:

Copie e cole o código a seguir para criar um componente que utiliza a tag
<Image> para exibir uma imagem:
 

import React from 'react';

import { Text, View, Image } from 'react-native';

 

const CatApp = () => {

  return (

    <View>

      <Image

        source={{

          uri: 'https://reactnative.dev/docs/assets/p_cat1.png',

        }}

        style={{ width: 200, height: 200 }}

      />

      <Text>Hello, I am your cat!</Text>

    </View>

  );

};

 

export default CatApp;

 

Agora, você sabe como incorporar imagens em seu aplicativo React Native.

 

5. Desenvolvendo Seu Aplicativo:

 

Após a conclusão das atividades e com base nos códigos e conhecimentos
adquiridos, é hora de desenvolver o seu aplicativo, levando em consideração os
requisitos apresentados na contextualização. Utilize as habilidades e os
componentes do React Native que você aprendeu para criar um aplicativo eficaz
que atenda às necessidades da empresa "Meeting". Certifique-se de incorporar
os princípios do desenvolvimento React Native, como a criação de componentes,
o uso de props e a exibição de imagens, para alcançar os objetivos definidos.
Este é o momento de aplicar seus conhecimentos e criar uma presença sólida no
mercado móvel para a empresa.

- Resultados esperados  ✨

Após seguir esses passos, você teve uma compreensão inicial dos princípios do
React Native, incluindo como criar componentes, utilizar props e adicionar
imagens. Estas são as bases para a construção de aplicativos móveis eficazes e
de alta qualidade. Com base nos códigos acima você verá os seguintes
componentes que serão base para a construção do seu aplicativo.


