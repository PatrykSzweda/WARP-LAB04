# lab04
Poznanie workflows

## Kiedy się uruchamia
- ręcznie (`workflow_dispatch`),
- push na `main`,
- pull request do `main`.

## Projekt
`lab04` (`./lab04/lab04.csproj`), .NET `10.0.x`.

## Co robi workflow
1. Checkout repozytorium i setup .NET.
2. Sprawdzenie struktury repozytorium (`scripts/check-repository.sh`).
3. Restore zależności.
4. Build w konfiguracji `Release`.
5. Publish do `./artifacts/app`.
6. Upload artefaktu.
7. Uruchomienie projektu (`dotnet run`).

## Artefakt
Nazwa: `app-<sha commita>`, przechowywany 7 dni.

## Gdzie to znaleźć
- Logi: zakładka **Actions** -> wybrany run -> job `build`.
- Artefakt: ten sam run, sekcja **Artifacts** na dole strony podsumowania.
