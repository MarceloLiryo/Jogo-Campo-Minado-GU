# Campo Minado em C

Trabalho de Linguagem de Programação I (LP1), desenvolvido por **Marcelo Líryo** em C com a raylib. Além do Campo Minado clássico, o jogo tem quatro dificuldades, cronômetro, salvamento e um modo Boss em que o tabuleiro se expande durante a partida.

## Jogar no Windows

Clone o repositório pelo PowerShell.

```powershell
git clone https://github.com/MarceloLiryo/Jogo-Campo-Minado-GU.git
cd Jogo-Campo-Minado-GU
```

`jogo.exe` é o executável para Windows de 64 bits e já inclui a raylib. Dê dois cliques nele na pasta raiz ou execute pelo PowerShell.

```powershell
.\jogo.exe
```

Mantenha `Stereohearts.mp3` e `comicbd.ttf` ao lado de `jogo.exe`. É nessa pasta que o jogo também lê e grava `savegame.dat`.

Digite um nome e pressione **Enter**. No menu, pressione **1** para Fácil, **2** para Médio, **3** para Difícil, **4** para Boss ou **5** para carregar o último salvamento. **A música começa quando você entra em uma partida.** Se ficar sem som durante a partida, confira se o MP3 está ao lado do executável, o volume do jogo no mixer do Windows e a tecla **M**.

| Controle | Ação |
| --- | --- |
| Botão esquerdo | Abrir uma casa |
| Botão direito | Colocar ou retirar uma bandeira |
| **M** | Pausar ou retomar a música |
| **S** | Salvar e voltar ao menu |
| **R** | Voltar ao menu após vitória ou derrota |
| **Esc** | Fechar o jogo |

## Compilar no Windows

Você precisa do **GCC de 64 bits** no PATH e do pacote **raylib 5.5 para MinGW-w64 de 64 bits**. Extraia o ZIP e localize a pasta que contém `include` e `lib`. [GCC via MSYS2 UCRT64](https://www.msys2.org/docs/environments/#ucrt64) · [Baixar a raylib 5.5](https://github.com/raysan5/raylib/releases/download/5.5/raylib-5.5_win64_mingw-w64.zip)

Na raiz do repositório, abra o PowerShell e rode os comandos abaixo com `RAYLIB_DIR` apontando para a pasta que você extraiu.

```powershell
$env:RAYLIB_DIR = 'C:\raylib-5.5_win64_mingw-w64'
gcc -std=c11 -Wall -Wextra -O2 "TRABALHO GRIMALDO/jogo.c" -o jogo.exe -I "$env:RAYLIB_DIR/include" -L "$env:RAYLIB_DIR/lib" -l:libraylib.a -lopengl32 -lgdi32 -lwinmm
if ($LASTEXITCODE -eq 0) { .\jogo.exe }
```

A compilação atualiza `jogo.exe` na raiz. A opção `-l:libraylib.a` usa a biblioteca estática, então o executável pode ser aberto no Explorer sem uma DLL da raylib.

No **VS Code**, abra a pasta do repositório a partir de uma sessão com `gcc` no PATH e `RAYLIB_DIR` definida. Use **Ctrl+Shift+B** para compilar ou selecione a tarefa **Executar Campo Minado** para compilar e jogar.

## Permissão de uso

Você pode usar, estudar, modificar e redistribuir o código, inclusive para fins comerciais. Ao reutilizá-lo, dê o devido crédito ao autor, **Marcelo Líryo**. O software é fornecido como está, sem garantia.

## Considerações finais

Este projeto foi meu *magnum opus* do ano... Então, ao Prof. Dr. José Grimaldo da Silva Filho que estará checando o código, saiba que fiz grande esforço e tive muito carinho por ele.
