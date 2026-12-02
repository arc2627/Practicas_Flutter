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



### Añadir función de mostrar versión



const version = '0.0.1';



void main(List<String> arguments) {

&#x20; if(arguments.isEmpty){

&#x20;   print('Hello, Dart!');

&#x20; } else if (arguments.first == 'version'){

&#x20;   print('Dartpedia CLI version $version');

&#x20; }

}



dart .\\bin\\cli.dart version



### Añadir función printUsage



void printUsage(){

&#x20; print(

&#x20;   "The following commands are valid: 'help', 'version', 'search <ARTICLE-TITLE>"

&#x20; );

}



### Añadir comando help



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



### Integrar comando search en main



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



### Definir función searchWikipedia



void searchWikipedia(List<String>? arguments){

&#x20; print('searchWikipedia received arguments: $arguments');

}



### Llamar a searchWikipedia desde main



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





### Manejar los argumentos para montar el título del artículo



import 'dart:io';



void searchWikipedia(List<String>? arguments) {

&#x20; final String articleTitle;



&#x20; // If the user didn't pass in arguments, request an article title.

&#x20; if (arguments == null || arguments.isEmpty) {

&#x20;   print('Please provide an article title.');

&#x20;   // Await input and provide a default empty string if the input is null.

&#x20;   articleTitle = stdin.readLineSync() ?? '';

&#x20; } else {

&#x20;   // Otherwise, join the arguments into a single string.

&#x20;   articleTitle = arguments.join(' ');

&#x20; }



&#x20; print('Current article title: $articleTitle');

}



### Terminar de implementar searchWikipedia



void searchWikipedia(List<String>? arguments) {

&#x20; final String articleTitle;



&#x20; // If the user didn't pass in arguments, request an article title.

&#x20; if (arguments == null || arguments.isEmpty) {

&#x20;   print('Please provide an article title.');

&#x20;   // Await input and provide a default empty string if the input is null.

&#x20;   articleTitle = stdin.readLineSync() ?? '';

&#x20; } else {

&#x20;   // Otherwise, join the arguments into a single string.

&#x20;   articleTitle = arguments.join(' ');



&#x20;   print('Looking up articles about "$articleTitle". Please wait.');

&#x20;   print('Here ya go!');

&#x20;   print('(Pretend this is an article about "$articleTitle")');

&#x20; }



dart bin/cli.dart search Dart Programming

dart bin/cli.dart search



