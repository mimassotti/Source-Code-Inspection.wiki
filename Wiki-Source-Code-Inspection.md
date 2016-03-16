<h1>
    Engenharia de Requisitos
</h1>
<p>
    <a>
        As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a
        passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.
    </a>
    <a
        id="_anchor_1"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_1"
        name="_msoanchor_1"
    >
        [P1]
    </a>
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
    <img width="262" height="239" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image002.gif"/>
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
                    <a>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</a>
                    <a
                        id="_anchor_2"
                        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_2"
                        name="_msoanchor_2"
                    >
                        [P2]
                    </a>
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
    <img width="223" height="186" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image004.gif"/>
</p>
<h1>
    2 Projeto Orientado a Objetos
</h1>
<h2>
    2.1 <a>Diagrama de Classes Principal</a>
    <a
        id="_anchor_3"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_3"
        name="_msoanchor_3"
    >
        [P3]
    </a>
</h2>
<p align="center">
    <a>
        <img width="566" height="287" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image006.gif"/>
    </a>
    <a
        id="_anchor_4"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_4"
        name="_msoanchor_4"
    >
        [P4]
    </a>
</p>
<h2>
    2.2 Diagrama de Classes de interação
</h2>
<p align="center">
    <img width="403" height="99" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image008.gif"/>
</p>
<h2>
    2.3 Diagrama de Seqüência – Inserir dinheiro
</h2>
<p align="center">
    <a></a>
    <a>
        <img width="444" height="201" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image010.gif"/>
    </a>
    <a
        id="_anchor_5"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_5"
        name="_msoanchor_5"
    >
        [P5]
    </a>
    <a
        id="_anchor_6"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_6"
        name="_msoanchor_6"
    >
        [P6]
    </a>
</p>
<h2>
    2.4 Diagrama de Seqüência – Solicitar bilhete
</h2>
<p align="center">
    <a>
        <img width="444" height="207" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image012.gif"/>
    </a>
    <a
        id="_anchor_7"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_7"
        name="_msoanchor_7"
    >
        [P7]
    </a>
</p>
<h2>
    2.5 Diagrama de Seqüência – Solicitar troco
</h2>
<p align="center">
    <a></a>
    <a>
        <img width="759" height="223" src="file:///C:/Users/31449530/AppData/Local/Temp/msohtmlclip1/01/clip_image014.gif"/>
    </a>
    <a
        id="_anchor_8"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_8"
        name="_msoanchor_8"
    >
        [P8]
    </a>
    <a
        id="_anchor_9"
        href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msocom_9"
        name="_msoanchor_9"
    >
        [P9]
    </a>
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
<p align="center">
    Tabela 1. Defeitos de requisitos [Shull 1998].
</p>
<div align="center">
    <table border="1" cellspacing="0" cellpadding="0">
        <tbody>
            <tr>
                <td width="147" valign="top">
                    <p>
                        <strong>Tipos de Defeito </strong>
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        <strong>Descrição </strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td width="147" valign="top">
                    <p>
                        Omissão
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        Deve-se à omissão ou negligência de alguma informação necessária ao desenvolvimento do software.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="147" valign="top">
                    <p>
                        Ambiguidade
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas
                        interpretações.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="147" valign="top">
                    <p>
                        Fato incorreto
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        Informações dos artefatos do sistema que são contraditórias com o conhecimento que se tem do domínio da aplicação.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="147" valign="top">
                    <p>
                        Inconsistência
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        Ocorre quando duas ou mais informações são contraditórias entre si.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="147" valign="top">
                    <p>
                        Informação estranha
                    </p>
                </td>
                <td width="411" valign="top">
                    <p>
                        Informação desnecessária incluída nos requisitos do software que esta sendo desenvolvido
                    </p>
                </td>
            </tr>
        </tbody>
    </table>
</div>
<p align="center">
    Tabela 2. Defeitos de código [Jones 2009].
</p>
<div align="center">
    <table border="1" cellspacing="0" cellpadding="0">
        <tbody>
            <tr>
                <td width="143" valign="top">
                    <p>
                        <strong>Tipos de Defeito </strong>
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        <strong>Descrição </strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Comissão
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja implementação é diferente do que foi
                        especificado.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Inicialização
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Ocorre quando se tenta acessar uma variável que não foi inicializada.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Computação
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Similar ao defeito de comissão; ocorre quando um valor é definido erroneamente para uma variável.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Desempenho
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Algumas rotinas executam comandos ou laços (<em>loops</em>) desnecessários.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Controle
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Ocorre quando um comando de desvio condicional é usado de forma incorreta.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Excesso
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Existem trechos de código irrelevantes e desnecessários.
                    </p>
                </td>
            </tr>
            <tr>
                <td width="143" valign="top">
                    <p>
                        Dados
                    </p>
                </td>
                <td width="408" valign="top">
                    <p>
                        Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um
                        vetor/matriz).
                    </p>
                </td>
            </tr>
        </tbody>
    </table>
</div>
<h1>
    4 Referências
</h1>
<p>
    Pötter, H.; Schots, M. , 2011. InspectorX: <em>Um Jogo para o Aprendizado em Inspeção de Software</em>. Anais do FEES11 - Fórum de Educação em Engenharia
    de Software, São Paulo-SP, Brasil.
</p>
<p>
    Jones, C., 2009. <em>Software Engineering Best Practices</em>, McGraw-Hill Inc., New York, USA.
</p>
<p>
    Shull, F., 1998. <em>Developing Techniques for Using Software Documents: A Series of Empirical Studies</em>, Ph.D. Thesis, University of Maryland, College
    Park.
</p>
<div>
    <hr align="left" size="1" width="33%"/>
    <div>
        <div id="_com_1">
            <a name="_msocom_1"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_1"
                >
                    [P1]
                </a>
                Não existe especificação se sobre haver a devolução de troco para o usuário da maquina. Tipo: Ambiguidade, Severidade: media
            </p>
        </div>
    </div>
    <div>
        <div id="_com_2">
            <a name="_msocom_2"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_2"
                >
                    [P2]
                </a>
                Não existe especificação quanto ao oque acontece no sistema caso a maquina não possua troco para devolução. Tipo: omissão, severidade alta
            </p>
        </div>
    </div>
    <div>
        <div id="_com_3">
            <a name="_msocom_3"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_3"
                >
                    [P3]
                </a>
                Não existe operação de soma do saldo da classe ticketMachine, sendo especificado nos requisitos, Tipo: Omissão, severidade: Alta
            </p>
        </div>
    </div>
    <div>
        <div id="_com_4">
            <a name="_msocom_4"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_4"
                >
                    [P4]
                </a>
                Não é especificado como o troco é montado, uma vez que um troco tem varias formas de ser formado, tipo: Omissao, severidade: media
            </p>
        </div>
    </div>
    <div>
        <div id="_com_5">
            <a name="_msocom_5"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_5"
                >
                    [P5]
                </a>
                No diagrama de sequencia “inserir dinheiro” falta as operações do sistema em relação a validação do dinheiro inserido. Tipo Omissão.
                Severidade: media
            </p>
        </div>
    </div>
    <div>
        <div id="_com_6">
            <a name="_msocom_6"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_6"
                >
                    [P6]
                </a>
                A mensagem devolvida nos retornos dos diagramas de sequencia não é clara em relação a mensagem retornada. Tipo: omissão, Severidade: baixa
            </p>
        </div>
    </div>
    <div>
        <div id="_com_7">
            <a name="_msocom_7"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_7"
                >
                    [P7]
                </a>
                A mensagem devolvida nos retornos dos diagramas de sequencia não é clara em relação a mensagem retornada. Tipo: omissão, Severidade: baixa
            </p>
        </div>
    </div>
    <div>
        <div id="_com_8">
            <a name="_msocom_8"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_8"
                >
                    [P8]
                </a>
                No diagrama de sequencia “solicitar troco” a numeração dos passos não estão bem definidas. Tipo: inconsistência , severidade: media
            </p>
        </div>
    </div>
    <div>
        <div id="_com_9">
            <a name="_msocom_9"></a>
            <p>
                <a
                    href="file:///E:/faculdade/4%C2%BA%20semestre/Engenharia%20de%20Software%20II/Lab/lab%202/Lab02.%20Pr%C3%A1tica%20-%20Ticket%20Machine%20-%20Inspe%C3%A7%C3%A3o.doc#_msoanchor_9"
                >
                    [P9]
                </a>
                A mensagem devolvida nos retornos dos diagramas de sequencia não é clara em relação a mensagem retornada. Tipo: omissão, Severidade: baixa
            </p>
        </div>
    </div>
</div>