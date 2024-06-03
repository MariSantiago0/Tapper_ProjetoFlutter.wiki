# Tópicos 
- Figma
- Aplicação dos Códigos

### Figma  
Para o desenvolvimento do aplicativo, usamos como referência o projeto feito anteriormente pelo figma.

<img src="https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/tudo%20(1).png?raw=true" alt="figma" width="400"/>

# Aplicação dos Códigos

## Home
![Home](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/home2.png?raw=true)

## Código
### Estado de MyHomePage 

#### AppBar: Esse código está em todas as outras páginas
```
class _MyHomePageState extends State<MyHomePage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,// cor da appbar
        actions: [
          IconButton(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => const MyApp()),
              ); // botão para ir à página home
            },
            icon: const Icon(Icons.home,
                color: Color.fromARGB(255, 255, 0, 0), size: 30.0),
          ),// icon e cor
          IconButton(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => const SobrePag()),
              ); // botão para ir à página que detalha o jogo
            },
            icon: const Icon(Icons.sports_esports,
                color: Color.fromARGB(255, 255, 0, 0), size: 30.0),
          ), // icon e cor
          IconButton(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => const ImgPag()),
              ); // botão para ir à página de imagens do jogo
            },
            icon: const Icon(Icons.image,
                color: Color.fromARGB(255, 255, 0, 0), size: 30.0),
          ), // icon e cor
        ],
        title: SizedBox(
          height: 45,
          child: Image.asset(
            'img/title.png',
          ),
        ),
        centerTitle: true,
      ), // tudo centralizado e com a foto de encaixada na appbar 
```
#### Corpo do App, Listview e Scaffold: Conteúdo de Scroll que resume o jogo, e uma foto do personagem
```
      body: ListView(
        padding: const EdgeInsets.all(20.0),
        children: [
          Container(
            decoration: BoxDecoration(
              color: Color.fromARGB(255, 243, 217, 132), // Cor do fundo
              borderRadius: BorderRadius.circular(8), // Borda arredondada 
            ),
            padding: const EdgeInsets.all(10), // Espaçamento interno 
            child: const Text(
              '  Tapper é um jogo lançado em 1984 e distribuído pela Sega onde o jogador entra na pele de um bartender e precisa atender os clientes o mais rápido possível.',
              style: TextStyle(
                fontSize: 30,
                color: Color.fromRGBO(88, 134, 87, 1), // Cor do texto
              ),
            ),
          ),
          Container(
            color: Color.fromRGBO(88, 134, 87, 1), // Cor da barra
            height: 5, // Altura da barra
            margin: EdgeInsets.symmetric(vertical: 10), // Espaçamento vertical em torno da barra
          ),
          Center( child: Container(
            decoration: BoxDecoration(
              color: Color.fromARGB(255, 243, 217, 132), // Cor do fundo
              borderRadius: BorderRadius.circular(8), // Borda arredondada 
            ),
            padding: const EdgeInsets.all(8), // Espaçamento interno 
            child: const Text(
              'Bartender',
              style: TextStyle(
                fontSize: 30,
                color: Color.fromRGBO(88, 134, 87, 1), // Cor do texto
              ),
            ),)
          ),
          const Image(image: AssetImage('img/tapper.png')),
        ],
      ),
    );
  }
}
```


## Sobre o Jogo
![Sobre1](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/sobre2.png?raw=true)

![Sobre2](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/sobre2.2.png?raw=true)

![Sobre3](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/sobre2.3.png?raw=true)

![Sobre4](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/sobre2.4.png?raw=true)

## Código
### Estado de MyHomePage 

####  Corpo do App, SingleChildScrollView: Conteúdo de Scroll que detalha o jogo, e fotos do jogo em ação.
```
      body: Center(
        child: SingleChildScrollView(
          child: Padding(
            padding: const EdgeInsets.all(20.0),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                Text(
                  'Sobre o Jogo',
                  style: TextStyle(
                    fontSize: 35,
                    fontWeight: FontWeight.bold,
                    foreground: Paint()
                      ..style = PaintingStyle.fill
                      ..color = Color.fromARGB(255, 255, 0, 0),
                  ), // Titulo
                ),
                Container(
                  decoration: BoxDecoration(
                    color: Color.fromARGB(255, 243, 217, 132), 
                    borderRadius: BorderRadius.circular(8), // Borda arredondada 
                  ),
                  padding: const EdgeInsets.all(8), // Espaçamento interno 
                  child: const Text(
                    ' Sirva os clientes e os mande para longe dos barris de cerveja. Essa ideia foi desenvolvida pela Sega, onde você cuida de um bar e seus clientes estão sedentos por cerveja e você os servirá, mas cuidado com os clientes mais beberrões, eles irão devolver o copo e você não pode deixar cair.',
                    style: TextStyle(
                      fontSize: 30,
                      color: Color.fromRGBO(88, 134, 87, 1),
                    ), // Caixa de Texto com um container para simular uma caixa
                  ),
                ),
                SizedBox(height: 20),
                Text(
                  ' Versões do Jogo',
                  style: TextStyle(
                    fontSize: 32,
                    fontWeight: FontWeight.bold,
                    foreground: Paint()
                      ..style = PaintingStyle.fill
                      ..color = Color.fromRGBO(88, 134, 87, 1),
                  ),
                ), // Titulo

                 Text(
                  'Atari',
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                    foreground: Paint()
                      ..style = PaintingStyle.fill
                      ..color = Color.fromRGBO(88, 134, 87, 1),
                  ), // Descrição
                ),
                
                Container(
                  width: 250, // largura desejada
                  height: 250, // altura desejada
                  margin: EdgeInsets.zero, 
                  padding: EdgeInsets.zero,
                  child: Image.asset('img/atari.png'), 
                ), 
              
                Text(
                  'Arcade',
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                    foreground: Paint()
                      ..style = PaintingStyle.fill
                      ..color = Color.fromRGBO(88, 134, 87, 1),
                  ),
                ),

                Container(
                  width: 250, // largura desejada
                  height: 250, // altura desejada
                  margin: EdgeInsets.zero, 
                  child: Image.asset('img/arcade.png'), 
                ),
          
                Container(
                  decoration: BoxDecoration(
                    color: Color.fromARGB(255, 243, 217, 132), 
                    borderRadius: BorderRadius.circular(8),  
                  ),
                  padding: const EdgeInsets.all(8), 
                  child: const Text(
                    ' O jogo possui duas versões, uma de arcade e uma de Atari, onde a versão de arcade é mais detalhada do que a de Atari, que é em 8-bits, e chegou a ter uma parceria com a marca famosa de cerveja Budweiser.',
                    style: TextStyle(
                      fontSize: 30,
                      color: Color.fromRGBO(88, 134, 87, 1), 
                    ),
                  ),
                ),
                 Container(
                   color: Color.fromRGBO(88, 134, 87, 1), 
                   height: 5, // Altura da barra
                   margin: EdgeInsets.symmetric(vertical: 10), // Espaçamento vertical em torno da barra
                  ), // Barra verde
                Text(
                  'Gameplay',
                  style: TextStyle(
                    fontSize: 35,
                    fontWeight: FontWeight.bold,
                    foreground: Paint()
                      ..style = PaintingStyle.fill
                      ..color = const Color.fromARGB(255, 255, 0, 0),
                  ),
                ),
                 Container(
                  decoration: BoxDecoration(
                    color: Color.fromARGB(255, 243, 217, 132), 
                    borderRadius: BorderRadius.circular(8), 
                  ),
                  padding: const EdgeInsets.all(8),
                  child: const Text(
                    ' O jogador é o bartender que precisa atender seus clientes rapidamente, existem 4 balcões onde ficam os clientes querendo sua cerveja, o jogador precisa ser ágil para atender todos os clientes a tempo e não deixar com que os copos (que alguns clientes jogam de volta para o bartender) caiam. Existe um minigame no fim de cada fase onde um homem mascarado balança as cervejas e o jogador precisa acertar qual foi a cerveja que não foi chacoalhada.',
                    style: TextStyle(
                      fontSize: 30,
                      color: Color.fromRGBO(88, 134, 87, 1), // Cor do texto
                    ),
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

```

## Imagens do Jogo

![Img1](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/img1app.png?raw=true)

![Img2](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/imgs2.png?raw=true)

![img3](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/imgs3.png?raw=true)

![imgs4](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/imgs4.png?raw=true)

![imgs5](https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/img5.png?raw=true)

## Código
### Estado de MyHomePage 

####  Corpo do App, SingleChildScrollView: Conteúdo de Scroll que passa fotos do jogo em ação.
```
      body: Center(
        child: SingleChildScrollView(
          child: Padding(
            padding: const EdgeInsets.all(20.0),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                const Text(
                  'Imagens do Jogo',
                  style: TextStyle(
                    fontSize: 35,
                    fontWeight: FontWeight.bold,
                    color: Color.fromARGB(255, 255, 0, 0),
                  ),
                ),
                const SizedBox(height: 20), // Espaço entre o título e a primeira imagem
                buildImageContainer('img/posterarcade.png', 'Poster do Arcade'),
                buildImageContainer('img/posteratari.png', 'Poster do Atari'),
                Container(
                  height: 5,
                  width: 300,
                  color: Color.fromRGBO(88, 134, 87, 1),
                  margin: const EdgeInsets.symmetric(vertical: 20),
                ),
                buildImageContainer('img/menuarcade.png', 'Menu do Arcade'),
                buildImageContainer('img/menuatari.png', 'Menu do Atari'),
                buildImageContainer('img/arcade.png', 'Arcade'),
                buildImageContainer('img/atari.png', 'Atari'),
                buildImageContainer('img/minigamearcde.png', 'Minigame do Arcade'),
                buildImageContainer('img/minigameatari.png', 'Minigame do Atari'),
              ],// Imagens centralizadas na tela com uma descrição da onde é
            ),
          ),
        ),
      ),
    );
  }
}
```


