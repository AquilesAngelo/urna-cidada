# 🗳️ Urna Cidadã – Simulador educativo de urna eletrônica

> **English summary:** Educational electronic voting machine simulator built with Java Swing and Firebase Cloud Firestore. It features sequential voting for two offices (city councilor – proportional, 3 digits; mayor – majoritarian, 2 digits), cloud persistence and a local fallback mode. All candidates and parties are fictional.

Simulador em Java (Swing) com votação sequencial para dois cargos (**Vereador** – proporcional, 3 dígitos; **Prefeito** – majoritário, 2 dígitos) e persistência no Cloud Firestore (Firebase). Candidatos e partidos fictícios, sem vínculo com candidatos reais.

## 📸 Demonstração

Veja a urna funcionando com gravação dos votos no Firebase

https://github.com/user-attachments/assets/b8cf4fb7-7d0a-44f1-ad7b-f5d15ddd1483




## ▶️ Executar sem instalar nada (Windows)

1. Baixe o `UrnaV3.zip` na aba **Releases** deste repositório e extraia.
2. Copie o arquivo `firebase-chave.json` (fornecido separadamente) para a pasta `UrnaV3`, ao lado do `UrnaV3.exe`.
3. Dê dois cliques em `UrnaV3.exe`.

> Sem o `firebase-chave.json`, a urna funciona em **modo local** (os votos não são enviados à nuvem).

## 🕹️ Como usar o simulador

A votação acontece em duas etapas, nesta ordem:

1. **Vereador** – digite o número de **3 dígitos** do candidato.
2. **Prefeito** – digite o número de **2 dígitos** do candidato.

Em cada etapa:

1. Digite o número usando o teclado da urna.
2. Confira os dados do candidato exibidos na tela (nome, partido e foto).
3. Pressione **CONFIRMA** para registrar o voto, **CORRIGE** para digitar novamente ou **BRANCO** para votar em branco.
4. Ao confirmar o voto para Prefeito, a votação daquele eleitor é concluída e a urna fica pronta para o próximo.

> Se digitar um número que não existe, a urna indica voto nulo.

### 👥 Candidatos disponíveis

Todos os candidatos são **fictícios**.

#### Vereador (3 dígitos)

| Número | Candidato | Partido |
| ------ | --------- | ------- |
| 745 | Adrian Mauricio | Roxo |
| 890 | Paula Dino | Laranja |

#### Prefeito (2 dígitos, com vice)

| Número | Candidato | Partido | Vice |
| ------ | --------- | ------- | ---- |
| 19 | Bianca Souza | Amarelo | Caio Ramos |
| 31 | Pedro Carreiro | Verde | Lia Matos |
| 68 | Alberto Valente | Azul | Davi Leal |

## 🔐 Mesário

Para encerrar a votação, use o menu **Mesário → Encerrar votação** e informe a senha:

```
Senha: 1234
```

> A senha está definida no código em `UrnaFrame.SENHA_MESARIO`. Por se tratar de um simulador educativo, ela é fixa e pública; em um sistema real, ela seria armazenada e validada de forma segura.

## 🛠️ Desenvolvimento

- Abrir o projeto no IntelliJ (Maven). Executar `urna.Main`.
- Fotos dos candidatos em `fotos/<número>.jpg` ou `.png`.
- A chave do Firebase **não é versionada** (`firebase-chave.json` está no `.gitignore`).
- Para gerar o executável no Windows, use o `gerar-exe.bat`.

## 🧱 Estrutura

`Candidato` (abstrata) → `CandidatoProporcional`, `CandidatoMajoritario` · `Cargo` · `Urna` · `VotoRepositorio` → `VotoRepositorioFirestore`, `VotoRepositorioLocal` · `UrnaFrame` (interface Swing).

## ⚙️ Tecnologias

Java · Swing · Maven · Firebase Cloud Firestore

## ⚠️ Aviso

Sem o `firebase-chave.json`, a urna roda em modo local, sem enviar dados à nuvem.

Este é um projeto **educativo**. Os candidatos e partidos são fictícios e o simulador não tem qualquer validade eleitoral.
