<h1>
    1 Engenharia de Requisitos
</h1>
<p>
    As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a
    passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.
</p>
<h2>
    1.1 Catálogo dos Atores
</h2>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="159" valign="top">
                <p>
                    <strong>Ator</strong>
                </p>
            </td>
            <td width="417" valign="top">
                <p>
                    <strong>Descrição</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="159" valign="top">
                <p>
                    Cliente
                </p>
            </td>
            <td width="417" valign="top">
                <p>
                    Usuário da máquina de vender bilhetes.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<h2>
    1.2 Diagrama dos Casos de Uso
</h2>
<p align="center">
    <img width="262" height="239" src="http://i.imgur.com/MScVTmx.png"/>
</p>
<h2>
    1.3 Especificação dos Casos de Uso
</h2>
<h3>
    1.3.1 CSU01 – Inserir dinheiro
</h3>
<table border="1" cellspacing="0" cellpadding="0" width="576">
    <tbody>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Identificador</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    CSU01
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Nome</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Inserir dinheiro
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Atores</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Cliente
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Sumário</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de
                    papel-moeda.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Complexidade</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Médio
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Regras de Negócio</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pré-condições</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pós-condição</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    O valor inserido é adicionado ao saldo total disponível.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Inclusão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Extensão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="576" colspan="2" valign="top">
                <p align="center">
                    <strong>Fluxo Principal</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Ator</strong>
                </p>
            </td>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Sistema</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p>
                    1. O Cliente insere uma nota de papel-moeda.
                </p>
            </td>
            <td width="288" valign="top">
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    3. O Sistema valida a nota de papel-moeda inserida.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    4. O Sistema adiciona o valor ao saldo disponível.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    5. O Sistema informa que a nota de papel-moeda foi aceita.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    6. O sistema informa o saldo atual. Caso de Uso é encerrado.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="576" colspan="2" valign="top">
                <p align="center">
                    <strong>Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Ator</strong>
                </p>
            </td>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Sistema</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    1. O Sistema devolve a nota de papel-moeda.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p>
                    3. O Cliente retira a nota de papel-moeda.
                </p>
            </td>
            <td width="288" valign="top">
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    4. Volta ao passo 6 do Fluxo Principal.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<h3>
    1.3.2 CSU02 – Solicitar bilhete
</h3>
<table border="1" cellspacing="0" cellpadding="0" width="576">
    <tbody>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Identificador</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    CSU02
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Nome</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Solicitar bilhete
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Atores</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Cliente
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Sumário</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Um único bilhete de transporte é impresso.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Complexidade</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Fácil
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Regras de Negócio</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pré-condições</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pós-condição</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Um bilhete é impresso e seu valor é debitado do saldo disponível.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Inclusão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Extensão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="576" colspan="2" valign="top">
                <p align="center">
                    <strong>Fluxo Principal</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Ator</strong>
                </p>
            </td>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Sistema</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p>
                    1. O Cliente solicita impressão do bilhete de transporte.
                </p>
            </td>
            <td width="288" valign="top">
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    2. O Sistema verifica o saldo e emite o bilhete.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    3. O sistema informa o saldo atual. Caso de Uso é encerrado.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="576" colspan="2" valign="top">
                <p align="center">
                    <strong>Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Ator</strong>
                </p>
            </td>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Sistema</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    1. O Sistema informa que o saldo é insuficiente.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    2. Volta ao passo 3 do Fluxo Principal.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<h3>
    1.3.2 CSU03 – Solicitar troco
</h3>
<table border="1" cellspacing="0" cellpadding="0" width="576">
    <tbody>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Identificador</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    CSU03
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Nome</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Solicitar troco
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Atores</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Cliente
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Sumário</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Complexidade</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    Fácil
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Regras de Negócio</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pré-condições</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pós-condição</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Inclusão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
        <tr>
            <td width="148" valign="top">
                <p>
                    <strong>Pontos de Extensão</strong>
                </p>
            </td>
            <td width="429" valign="top">
                <p>
                    N/D
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="576" colspan="2" valign="top">
                <p align="center">
                    <strong>Fluxo Principal</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Ator</strong>
                </p>
            </td>
            <td width="288" valign="top">
                <p align="center">
                    <strong>Ações do Sistema</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
                <p>
                    1. O Cliente solicita devolução do saldo restante como troco.
                </p>
            </td>
            <td width="288" valign="top">
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    3. O Sistema zera o valor do saldo.
                </p>
            </td>
        </tr>
        <tr>
            <td width="288" valign="top">
            </td>
            <td width="288" valign="top">
                <p>
                    3. O sistema informa o saldo atual. Caso de Uso é encerrado.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<h2>
    1.4 Protótipos
</h2>
<h3>
    1.4.1 Tela principal
</h3>
<p align="center">
    <img width="223" height="186" src="http://i.imgur.com/XYiEEwX.png"/>
</p>
<h1>
    2 Projeto Orientado a Objetos
</h1>
<h2>
    2.1 Diagrama de Classes Principal
</h2>
<p align="center">
    <img width="566" height="287" src="http://i.imgur.com/pFPLKC7.png"/>
</p>
<h2>
    2.2 Diagrama de Classes de interação
</h2>
<p align="center">
    <img width="403" height="99" src="http://i.imgur.com/WJih6si.png"/>
</p>
<h2>
    2.3 Diagrama de Seqüência – Inserir dinheiro
</h2>
<p align="center">
    <img width="444" height="201" src="http://i.imgur.com/mlBL6c8.png"/>
</p>
<h2>
    2.4 Diagrama de Seqüência – Solicitar bilhete
</h2>
<p align="center">
    <img width="444" height="207" src="http://i.imgur.com/Aesc9We.png"/>
</p>
<h2>
    2.5 Diagrama de Seqüência – Solicitar troco
</h2>
<p align="center">
    <img width="759" height="223" src="http://i.imgur.com/xtLmKsH.png"/>
</p>
<p>
    É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.
</p>
<h1>
    3 Inspeção
</h1>
<p>
    Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria
    (veja tabela abaixo) e quanto à severidade (baixa/média/alta).
</p>