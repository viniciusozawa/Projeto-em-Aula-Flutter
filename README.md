# projeto_aula

Aplicativo Flutter de estudo, criado a partir do template padrão (contador de cliques), configurado para rodar em Android, iOS, Web, Windows, Linux e macOS.

## Pré-requisitos

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart ^3.12.2)
- Um editor com suporte a Flutter (VS Code ou Android Studio) com os plugins de Flutter/Dart instalados
- Para rodar em dispositivo/emulador: Android Studio (Android) e/ou Xcode (iOS/macOS)

## Como rodar

Verifique se o ambiente está configurado corretamente:

```bash
flutter doctor
```

Instale as dependências:

```bash
flutter pub get
```

Liste os dispositivos disponíveis:

```bash
flutter devices
```

Execute o app (escolha o dispositivo/plataforma desejada):

```bash
flutter run
```

Para rodar diretamente em uma plataforma específica:

```bash
flutter run -d chrome    # Web
flutter run -d windows   # Windows desktop
flutter run -d android   # Android
```

## Testes

```bash
flutter test
```

## Estrutura do projeto

```
lib/main.dart   # ponto de entrada do app
test/           # testes automatizados
android/ ios/   # projetos nativos mobile
web/            # projeto web
windows/ linux/ macos/  # projetos desktop
```

## Recursos úteis

- [Documentação do Flutter](https://docs.flutter.dev/)
- [Primeiro app Flutter (codelab)](https://docs.flutter.dev/get-started/codelab)
- [Cookbook Flutter](https://docs.flutter.dev/cookbook)
- [Referência da API](https://api.flutter.dev/)
