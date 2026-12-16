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



&#x20; if (arguments == null || arguments.isEmpty) {

&#x20;   print('Please provide an article title.');

&#x20;   articleTitle = stdin.readLineSync() ?? '';

&#x20; } else {

&#x20;   articleTitle = arguments.join(' ');

&#x20; }



&#x20; print('Current article title: $articleTitle');

}



### Terminar de implementar searchWikipedia



void searchWikipedia(List<String>? arguments) {

&#x20; final String articleTitle;



&#x20; if (arguments == null || arguments.isEmpty) {

&#x20;   print('Please provide an article title.');

&#x20;   articleTitle = stdin.readLineSync() ?? '';

&#x20; } else {



&#x20;   articleTitle = arguments.join(' ');



&#x20;   print('Looking up articles about "$articleTitle". Please wait.');

&#x20;   print('Here ya go!');

&#x20;   print('(Pretend this is an article about "$articleTitle")');

&#x20; }



dart bin/cli.dart search Dart Programming

dart bin/cli.dart search


### Añadir la dependencia http

Añado http: ^1.4.0 a las dependencias

### Importar el paquete http

import 'package:http/http.dart' as http;

### Implementar getWikipediaArticle

Future<String> getWikipediaArticle(String articleTitle) async {
  final url = Uri.https(
    'en.wikipedia.org',
    'api/rest_v1/page/summary/$articleTitle'
  );

  final response = await http.get(url);

  if(response.statusCode == 200){
    return response.body;
  }

  return 'Error: Failed to fetch article "$articleTitle", Status code: ${response.statusCode}';
}

### Integrar la llamada de la API en searchWikipedia

void searchWikipedia(List<String>? arguments) async {
  final String articleTitle;

  if (arguments == null || arguments.isEmpty) {
    print('Please provide an article title.');
    final inputFromStdin = stdin.readLineSync();
    if(inputFromStdin == null || inputFromStdin.isEmpty){
      print('No article titles provided. Exiting.');
      return;
    }
    articleTitle = inputFromStdin;
  } else {
    articleTitle = arguments.join(' ');

    print('Looking up articles about "$articleTitle". Please wait.');

    var articleContent = await getWikipediaArticle(articleTitle);
    print(articleContent);
  }
}

### Actualizar la llamada a searchWikipedia 

void main(List<String> arguments) {
  if(arguments.isEmpty || arguments.first == 'help'){
    printUsage();
  } else if (arguments.first == 'version'){
    print('Dartpedia CLI version $version');
  } else if (arguments.first == 'wikipedia'){
   final inputArgs = arguments.length > 1 ? arguments.sublist(1) : null;
   searchWikipedia(inputArgs);
  } else {
    printUsage();
  }
}

### Ejecutar la aplicación

dart run bin/cli.dart wikipedia "Dart_(programming_language)"

dart run bin/cli.dart wikipedia

### Crear el paquete command_runner

dart create -t package command_runner

### Implementar la clase command_runner

/// Support for doing something awesome.
///
/// More dartdocs go here.
library;

export 'src/command_runner_base.dart';

// TODO: Export any libraries intended for clients of this package.

------------------------------------------------------------------------------

class CommandRunner {
  Future<void> run(List<String> input) async {
    print('CommandRunner received arguments: $input');
  }
}

------------------------------------------------------------------------------

import 'package:command_runner/command_runner.dart';

void main(List<String> arguments) async {
  var runner = CommandRunner();
  await runner.run(arguments);
}


### Añadir command_runner como dependencia

name: cli
publish_to: none
description: A sample command-line application.
version: 1.0.0
# repository: https://github.com/my_org/my_repo

environment:
  sdk: ^3.13.3

# Add regular dependencies here.
dependencies:
  path: ^1.9.0
  http: ^1.4.0
  command_runner:
    path: ../command_runner

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6

### Importar y usar el paquete command_runner

import 'package:command_runner/command_runner.dart';

void main(List<String> arguments) async {

  var runner = CommandRunner();
  await runner.run(arguments);
}

### Ejecutar la aplicación

dart run bin/cli.dart wikipedia Computer_programming


### Definir el enum OptionType

enum OptionType {
  flag, 
  option
}

### Definir la clase Option

enum OptionType {
  flag, 
  option
}

class Option {
  Option(this.name, 
  {required this.type,
  this.help,
  this.abbr,
  this.defaultValue,
  this.valueHelp,
  });

  final String name;
  final OptionType type;
  final String? help;
  final String? abbr;
  final Object? defaultValue;
  final String? valueHelp;

  String get usage {
    if(abbr != null){
      return '-$abbr,--$name: $help';
    }

    return '--$name: $help';
  }
}

### Definir la clase ArgResults

class ArgResults {
  String? command;
  String? commandArg;
  Map<Option, Object?> options = {};

  bool flag(String name){
    for(var option in options.keys.where(
      (option) => option.type == OptionType.flag,
      )){
      if(option.name == name) {
        return options[option] as bool;
      }
    }
    return false;
  }

  bool hasOption(String name) {
    return options.keys.any((option) => option.name == name);
  }

  ({Option option, Object? input}) getOption(String name){
    var mapEntry = options.entries.firstWhere(
      (entry) => entry.key.name == name || entry.key.abbr == name, 
    );
    return (option: mapEntry.key, input: mapEntry.value);
  }
}

### Exportar arguments desde el paquete

library;

export 'src/arguments.dart';
export 'src/command_runner_base.dart';

### Probar las clases en cli.dart


import 'package:command_runner/command_runner.dart';

void main() {
  final verboseOption = Option(
    'verbose',
    type: OptionType.flag,
    abbr: 'v',
    help: 'Display extra logging information.',
  );

  print('Defined option ${verboseOption.name}');
  print('Usage: ${verboseOption.usage}');
}


### Definir la clase abstracta CliElement y actualizar Option

abstract class CliElement {
  String get name;
  String? get help;
  Object? get defaultValue;
  String? get valueHelp;
  String get usage;
}

class Option extends CliElement{
  Option(this.name, 
  {required this.type,
  this.help,
  this.abbr,
  this.defaultValue,
  this.valueHelp,
  });

  @override
  final String name;
  final OptionType type;
  
  @override
  final String? help;
  final String? abbr;
 
  @override
  final Object? defaultValue;
  
  @override
  final String? valueHelp;

  @override
  String get usage {
    if(abbr != null){
      return '-$abbr,--$name: $help';
    }

    return '--$name: $help';
  }
}

### Definir la clase abstracta Command

import 'dart:async';
import 'dart:collection';
import 'command_runner_base.dart';

abstract class Command extends CliElement {
  
  @override
  String get name;
  
  String get description;

  bool get requiresArgument => false;

  late CommandRunner runner;

  @override
  String? help;

  @override
  String? defaultValue;

  @override
  String? valueHelp;

  final List<Option> _options = [];

  UnmodifiableSetView<Option> get options => UnmodifiableSetView(_options.toSet());

  void addFlag(
    String name, {
      String? help,
      String? abbr,
      String? valueHelp,
    }) {
      _options.add(
        Option(
          name,
          help: help,
          abbr: abbr,
          defaultValue: false,
          valueHelp: valueHelp,
          type: OptionType.flag
        ),
      );
    }

      void addOption(
    String name, {
    String? help,
    String? abbr,
    String? defaultValue,
    String? valueHelp,
  }) {
    _options.add(
      Option(
        name,
        help: help,
        abbr: abbr,
        defaultValue: defaultValue,
        valueHelp: valueHelp,
        type: OptionType.option,
      ),
    );
  }

  FutureOr<Object?> run(ArgResults args);

  @override
  String get usage {
    return '$name: $description';
  }
}

### Actualizar la clase CommandRunner

import 'dart:collection';
import 'dart:io';
import 'arguments.dart';

class CommandRunner {
  final Map<String, Command> _commands = <String, Command>{};

  UnmodifiableSetView<Command> get commands =>
      UnmodifiableSetView<Command>(<Command>{..._commands.values});

  Future<void> run(List<String> input) async {
    final ArgResults results = parse(input);
    if (results.command != null) {
      Object? output = await results.command!.run(results);
      print(output.toString());
    }
  }

  void addCommand(Command command) {
    _commands[command.name] = command;
    command.runner = this;
  }

  ArgResults parse(List<String> input) {
    var results = ArgResults();
    results.command = _commands[input.first];
    return results;
  }

  String get usage {
    final exeFile = Platform.script.path.split('/').last;
    return 'Usage: dart bin/$exeFile <command> [commandArg?] [...options?]';
  }
}


### Crear clase HelpCommand

import 'dart:async';
import 'arguments.dart';

class HelpCommand extends Command {
  HelpCommand() {
    addFlag(
      'verbose',
      abbr: 'v',
      help: 'When true, prints each command and its options.',
    );
    addOption(
      'command',
      abbr: 'c',
      help: 'Prints verbose usage for the specified command.',
    );
  }

  @override
  String get name => 'help';

  @override
  String get description => 'Prints usage information to the command line.';

  @override
  String? get help => 'Prints this usage information';

  @override
  FutureOr<Object?> run(ArgResults args) async {
    var usage = runner.usage;
    for (var command in runner.commands) {
      usage += '\n ${command.usage}';
    }

    return usage;
  }
}


### Actualizar cli.dart para usar CommandRunner

import 'package:command_runner/command_runner.dart';

const version = '0.0.1';
void main(List<String> arguments) {
  var commandRunner = CommandRunner()..addCommand(HelpCommand());
  commandRunner.run(arguments); 
}

### Ejecutar la aplicación

dart run bin/cli.dart help



### Crea una ArgumentException personalizada

class ArgumentException extends FormatException {

  final String? command;

  final String? argumentName;

  ArgumentException(
    super.message, [
    this.command,
    this.argumentName,
    super.source,
    super.offset,
  ]);

  @override
  String toString() {
    return 'ArgumentException: $message';
  }
}

### Implementa manejo de errores en CommandRunner

