# Comandos Linux
#### Crie o comando necessário para realizar as seguintes tarefas.Escreva a resposta na wiki de nome comandos:
#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
<pre> cat [nome_arquivo]  -n </pre>
#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
<pre> wc -l *java | sort -nr ou wc -l *java | sort -r -g</pre>
#### c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
<pre> find [nome_arquivo] *os.txt | wc -l ou ls | grep "os.txt" | wc -l
</pre>
#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
<pre> grep "main" *java</pre>
# Atividade supervisionada:

#### (I) Qual a função do comando history
<pre>O comando history nos permite visualizar um histórico/lista dos últimos comandos executados pelo Shell bash.  </pre>

#### (II) Qual o utilitário empregado para exibir a documentação de determinado comando? 
<pre> --help </pre>

#### (III) Qual a função do utilitário ou comando rsync?
<pre> Rsync é o comando utilizado para copiar e sincronizar arquivos e diretórios remotamente,permitindo assim sincronizar os arquivos em questão remotamente e localmente através de diretórios, em discos de  rede, realizar backups de dados e espelhamento entre dois computadores com Linux.</pre>

#### (IV) qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?
<pre> tail -f [nome_arquivo] </pre>
