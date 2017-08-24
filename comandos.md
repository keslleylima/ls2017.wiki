# Comandos Linux
#### Crie o comando necessário para realizar as seguintes tarefas.Escreva a resposta na wiki de nome comandos:
#### Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
<pre> cat < nome_arquivo> -n </pre>
#### Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
<pre> wc -l *java | sort -nr ou wc -l *java | sort -r -g</pre>
#### Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
<pre> find <nome_diretorio> *os.txt | wc -l ou ls | grep "os.txt" | wc -l
</pre>
#### Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
<pre> grep "main" *java</pre>
