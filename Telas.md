Aqui está sendo mostrado as telas do protótipo, além de especificar cada elemento que será utilizado e a navegação.

# Disposição das Telas
> ***
![telas](https://github.com/Renan-Nishitani/App-UNI2DAY/assets/166873368/8049ae2a-750d-4c89-94cb-1dbfb5568b99)
> ***

# Widgets

1. **Image:** Widget de imagem, no qual especificamente usaremos _image.asset("")_
2. **Text:** Wigdet de texto.
3. **ElevatedButton:** Botão que ao clicar irá direcionado para outra tela.
4. **IconButton:** Ícone com função de ao clicar direcionar para outra página.
5. **Icon:** Já diz no nome, são ícones para fácil visualização do usuário.
6. **Container:** Basicamente tentaremos usar esse widget para entrada e saída de dados dos usuários.

**Observação: As versões MVP serão implementadas nas Telas 3,4 e Home, como principal tela, inicial.**
> ***

# Navegação entre Telas
* Da tela 1 é possível ir para tela 2 ao clicar em login, é possível ir para tela 3 ao clicar em cadastrar e tela 4 ao clicar no IconButton (seta);
* Ao clicar em entrar (Tela 2 e 3) o usuário é redirecionado para a tela 1, sendo obrigado clicar na seta;
* Na tela 4 ao clicar na tela da faculdade, é direcionado à suas respectivas telas. EX: da USP é direcionado pra tela 8;
* Por fim, ao clicar no ícone de home é direcionado para a tela 4.
> ***

# Códigos dos Widgets (Simplificados)

### Para iconButton  
 ```  
child: IconButton(
            icon: Icon(Icons.favorite),
            onPressed: () {(Função a ser executada)},)    
```
   
### Para Image  
```  
 child: Image(  
            image: AssetImage('caminho/para/sua/imagem.jpg'),  
            width: 200, // largura desejada da imagem  
            height: 200, // altura desejada da imagem  ) 

```
 
### Para ElevatedButton
```
ElevatedButton(
            onPressed: () { Função a ser executada) },)
```

### Para Text
```
body: Center(
  child: Text(
            'Olá, mundo!',
            style: TextStyle(
              fontSize: 24, // tamanho da fonte
              fontWeight: FontWeight.bold, // negrito
              fontStyle: FontStyle.italic, // itálico
              color: Colors.blue, // cor do texto
            ),)
```  

### Para Icon
```
body: Center(
          child: Icon(
            Icons.star, // Ícone desejado
            size: 50, // tamanho do ícone
            color: Colors.yellow, // cor do ícone
          ),
        )
```

### Para Container
```
 body: Center(
          child: Container(
            width: 200, // largura do container
            height: 200, // altura do container
            color: Colors.blue, // cor de fundo do container
            child: Text(
              'Conteúdo do Container',
              style: TextStyle(
                color: Colors.white, // cor do texto dentro do container
                fontSize: 20, // tamanho do texto
              ),
            ),
          ),
``` 
    
### Para Row
```

 Row(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      GestureDetector(
                        onTap: () {},
                        child: Image.asset(
                          'assets/unesp.jpg', // Caminho para a terceira imagem
                          width: 200, // Largura da imagem
                          height: 100, // Altura da imagem
                        ),

```

### Para Sized Box
```
 const SizedBox(
                width:
               20),
```

### Para BottomNavigatorbar
```
bottomNavigationBar: Container(
          color: const Color(0xff172a3a), // Cor igual a da AppBar
          padding: const EdgeInsets.all(20.0),
          child: IconButton(
            icon: const Icon(
              home,
              color: Colors.white,
              size: 36.0, // Tamanho do ícone
            ),
```

### Para Widgetbuild  
```
Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Faculdade 1'),
      ),
```

### Para Margem
```
margin: const EdgeInsets.only(
                          bottom: 80.0, left: 300.0), // Margem do texto
                      child: const Text(
                        '  Ver Mais:',
                        style: TextStyle(
                          fontSize: 18,
                          color: Colors.white,
                        ),
```

### Para Appbar
```
 return Scaffold(
      appBar: AppBar(
        backgroundColor: const Color(0xff05376b), // Cor de fundo da AppBar
      ),```
```
> ***
 **Vale lembrar que esses códigos são apenas exemplos de como podem ser usados, e não necessariamente estão dispostos assim no projeto. Utilizamos os códigos como meio norteador para desenvolver todo o projeto, adicionando os elementos de acordo com o layout proposto nos protótipos.**
> ***