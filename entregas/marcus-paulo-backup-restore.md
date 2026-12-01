# Procedimento Técnico: Backup e Restauração de Dados no Windows — UC 3

* **Aluno(a):** Marcos Paulo [Coloque seu Sobrenome Completo]
* **Tema:** Backup e Restore

## 1. Objetivo
Garantir a segurança, integridade e recuperação completa dos arquivos pessoais e configurações do usuário antes de realizar formatação, troca de unidade de armazenamento (HD/SSD) ou manutenção corretiva no computador.

## 2. Ferramentas e Cuidados Técnicos
* **Ferramentas / Softwares:** HD Externo ou Pendrive (com espaço livre maior que o total de dados), Explorador de Arquivos do Windows, Prompt de Comando (`robocopy`) e navegadores (Google Chrome / Microsoft Edge).
* **Segurança / Boas Práticas:** Verificar a saúde física da mídia externa antes da cópia, não desconectar o dispositivo durante a transferência, conferir o espaço disponível no destino e utilizar nobreak ou bateria carregada para evitar queda de energia durante o processo.

## 3. Passo a Passo
1. Conecte a unidade externa de backup em uma porta USB (preferencialmente USB 3.0) e crie uma pasta raiz identificada com o nome do usuário e a data (ex.: `Backup_Usuario_01-12-2026`).
2. Localize o diretório do perfil do usuário no disco principal e identifique as pastas críticas (`Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos` e `Music`).
   ```bash
   # Caminho padrão dos arquivos do usuário no Windows:
   C:\Users\<NomeDoUsuario>\
   ```
3. Realize a cópia segura dos diretórios utilizando o utilitário nativo `robocopy` no Prompt de Comando (como Administrador) para preservar estruturas e evitar falhas em arquivos grandes:
   ```bash
   robocopy "C:\Users\<NomeDoUsuario>\Documents" "E:\Backup_Usuario\Documents" /E /Z /R:3 /W:5
   ```
4. Exporte os favoritos e senhas dos navegadores instalados (Menu > Favoritos > Gerenciador de Favoritos > Exportar favoritos em formato `.html`) e salve dentro da pasta de backup.
5. **Procedimento de Restore (Restauração):** Após concluir a manutenção ou reinstalação do sistema operacional, reconecte a mídia externa, copie os diretórios salvos de volta para `C:\Users\<NomeDoUsuario>\` e importe o arquivo `.html` de favoritos nos navegadores.

## 4. Como Validar (Teste Final)
- [ ] Comparar o tamanho total (em GB) e a quantidade de arquivos/pastas entre a origem e o destino para confirmar que nenhum dado ficou para trás.
- [ ] Abrir aleatoriamente documentos, fotos e vídeos já restaurados na máquina para garantir que os arquivos não estão corrompidos e que os favoritos voltaram ao navegador.