# Calculadora

Megalodonte Android application using **native** UI. The app targets Android 15 (API 35). Its screen uses only Megalodonte components.

Install JDK 17 and Android SDK Platform 35. The Gradle build requires checkouts
of `megalodonte-android`, `megalodonte-core`, `megalodonte-theme`, and
`megalodonte-reactivity`. Place them in this layout relative to the
project root:

```text
framework/
  megalodonte-android/
  libraries/
    megalodonte-core/
    megalodonte-theme/
    megalodonte-reactivity/
```

Set `MEGALODONTE_ANDROID_HOME` to `framework/megalodonte-android` when using
this layout. Alternatively, leave the variable unset and place the Android
checkout at `../../framework/megalodonte-android` relative to this project;
the three library checkouts must then be in `../../framework/libraries/`.
The build reads these locations from `settings.gradle.kts`. Then run:

```sh
./gradlew :app:assembleDebug :app:lintDebug
```

The APK is `app/build/outputs/apk/debug/app-debug.apk`. Open this directory in
Android Studio to run on an Android 15 device or emulator. If its editor shows
an import or constructor error while Gradle builds successfully, use **Sync
Project with Gradle Files** to refresh the local framework modules.

## Example behavior

Perform addition, subtraction, multiplication, and division with decimal numbers. Input errors and division by zero produce an on-screen message.

Enter two numbers (period or comma decimal separator), then choose an operation. Clear resets both fields.

The project was generated with `megalodonte-cli --platform android --mode native` and then completed as a functional sample. Run `./gradlew :app:assembleDebug :app:lintDebug :app:check` to validate it. The UI is native Android through Megalodonte; no WebView is used.

## Aviso de Propriedade Intelectual e Restrições de Uso

Este software é protegido por direitos de propriedade intelectual. Sua utilização
não implica a transferência de quaisquer direitos sobre seu código-fonte,
arquitetura, identidade visual, funcionalidades ou demais materiais que o compõem.

Salvo mediante autorização expressa do autor ou nas hipóteses permitidas pela
legislação aplicável, é estritamente proibido:

- Realizar engenharia reversa, descompilação ou desmontagem do software;
- Extrair, modificar ou reproduzir seu código-fonte indevidamente;
- Replicar, copiar, clonar ou distribuir, total ou parcialmente, seus materiais proprietários;
- Remover, alterar ou ocultar os créditos de autoria e avisos de propriedade intelectual;
- Apropriar-se de seus materiais ou reivindicar indevidamente a autoria sobre eles.

Qualquer reprodução ou utilização autorizada deverá preservar os devidos créditos
ao autor original. A simples atribuição de autoria não substitui a necessidade
de autorização prévia.

O descumprimento destas disposições poderá resultar nas medidas legais cabíveis.

### Autoria e Créditos

**Autor e desenvolvedor:** Eliezer Assunção de Paulo

**GitHub:** [eliezer-dev-software-enginner](https://github.com/eliezer-dev-software-enginner)

---

© 2026 Eliezer Assunção de Paulo. Todos os direitos reservados.
