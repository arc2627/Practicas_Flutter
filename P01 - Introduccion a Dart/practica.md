### Comprobar que Dart está instalado

dart --version



### Crear proyecto de Dart

mkdir dartpedia

cd dartpedia



dart create cli



### Ejecutar el programa por primera vez



cd cli

dart run



### Modificar el código



import 'package:cli/cli.dart' as cli;



void main(List<String> arguments) {

&#x20; print('Hello world: ${cli.calculate()}!');

}

\-------------------------------------------------

void main(List<String> arguments) {

&#x20; print('Hello, Dart!');

}



### Volver a ejecutar el programa



dart run



Añadir función de mostrar versión



const version = '0.0.1';



void main(List<String> arguments) {

&#x20; if(arguments.isEmpty){

&#x20;   print('Hello, Dart!');

&#x20; } else if (arguments.first == 'version'){

&#x20;   print('Dartpedia CLI version $version');

&#x20; }

}



dart .\\bin\\cli.dart version



Añadir función printUsage



void printUsage(){

&#x20; print(

&#x20;   "The following commands are valid: 'help', 'version', 'search <ARTICLE-TITLE>"

&#x20; );

}



Añadir comando help



void main(List<String> arguments) {

&#x20; if(arguments.isEmpty || arguments.first == 'help'){

&#x20;   printUsage();

&#x20; } else if (arguments.first == 'version'){

&#x20;   print('Dartpedia CLI version $version');

&#x20; } else {

&#x20;   printUsage();

&#x20; }

}



dart bin/cli.dart

dart bin/cli.dart version

dart bin/cli.dart help



Integrar comando search en main



void main(List<String> arguments) {

&#x20; if(arguments.isEmpty || arguments.first == 'help'){

&#x20;   printUsage();

&#x20; } else if (arguments.first == 'version'){

&#x20;   print('Dartpedia CLI version $version');

&#x20; } else if (arguments.first == 'search'){

&#x20;   print('Search command recognized!');

&#x20; } else {

&#x20;   printUsage();

&#x20; }

}



dart bin/cli.dart search



Definir función searchWikipedia



void searchWikipedia(List<String>? arguments){

&#x20; print('searchWikipedia received arguments: $arguments');

}



Llamar a searchWikipedia desde main



void main(List<String> arguments) {

&#x20; if(arguments.isEmpty || arguments.first == 'help'){

&#x20;   printUsage();

&#x20; } else if (arguments.first == 'version'){

&#x20;   print('Dartpedia CLI version $version');

&#x20; } else if (arguments.first == 'search'){

&#x20;  final inputArgs = arguments.length > 1 ? arguments.sublist(1) : null;

&#x20;  searchWikipedia(inputArgs);

&#x20; } else {

&#x20;   printUsage();

&#x20; }

}



dart bin/cli.dart search Dart Programming

dart bin/cli.dart search







