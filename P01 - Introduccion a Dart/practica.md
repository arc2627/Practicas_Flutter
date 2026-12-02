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







