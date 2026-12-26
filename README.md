<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#03080d">

<title>CYBER SHIELD | Proteção Digital</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #03080d;
    color: white;
    font-family: Arial, sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
}

/* FUNDO DIGITAL */

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background:
    linear-gradient(rgba(0,255,180,.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,255,180,.04) 1px, transparent 1px);
    background-size: 35px 35px;
    animation: grid 15s linear infinite;
    pointer-events: none;
    z-index: -1;
}

@keyframes grid {
    to {
        background-position: 35px 35px;
    }
}

.glow {
    position: fixed;
    width: 300px;
    height: 300px;
    background: #00ffae;
    filter: blur(150px);
    opacity: .13;
    top: 30%;
    left: 50%;
    transform: translateX(-50%);
    pointer-events: none;
    z-index: -1;
}

header {
    padding: 25px 15px;
    display: flex;
    justify-content: center;
    border-bottom: 1px solid #00ffae25;
}

.logo {
    font-size: 22px;
    font-weight: bold;
    letter-spacing: 4px;
    color: #00ffae;
    text-shadow: 0 0 15px #00ffae;
}

/* CONTEÚDO PRINCIPAL */

main {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 35px 20px;
}

.status {
    color: #00ffae;
    font-size: 11px;
    letter-spacing: 4px;
    margin-bottom: 30px;
    animation: blink 2s infinite;
}

@keyframes blink {
    50% {
        opacity: .3;
    }
}

/* ESCUDO */

.shield-container {
    position: relative;
    width: 170px;
    height: 180px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.shield {
    width: 130px;
    height: 150px;
    background: #00ffae0c;
    border: 2px solid #00ffae;
    clip-path: polygon(
        50% 0%,
        95% 20%,
        85% 75%,
        50% 100%,
        15% 75%,
        5% 20%
    );
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 65px;
    animation: pulse 3s infinite ease-in-out;
    filter: drop-shadow(0 0 20px #00ffae);
}

.ring {
    position: absolute;
    width: 170px;
    height: 170px;
    border: 1px solid #00ffae60;
    border-radius: 50%;
    animation: rotate 8s linear infinite;
}

.ring::after {
    content: "";
    position: absolute;
    width: 10px;
    height: 10px;
    background: #00ffae;
    border-radius: 50%;
    top: 10px;
    left: 50%;
    box-shadow: 0 0 15px #00ffae;
}

@keyframes rotate {
    to {
        transform: rotate(360deg);
    }
}

@keyframes pulse {
    0%, 100% {
        transform: scale(1);
    }
    50% {
        transform: scale(1.08);
    }
}

h1 {
    font-size: clamp(30px, 7vw, 53px);
    margin-top: 35px;
    letter-spacing: 3px;
}

h1 span {
    color: #00ffae;
    text-shadow: 0 0 20px #00ffae80;
}

.description {
    color: #9eafb9;
    max-width: 520px;
    line-height: 1.8;
    margin: 20px auto;
    font-size: 14px;
}

.features {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    margin: 25px 0;
}

.feature {
    border: 1px solid #00ffae40;
    background: #00ffae08;
    padding: 12px 16px;
    border-radius: 8px;
    color: #b8ffe4;
    font-size: 11px;
    letter-spacing: 1px;
}

.phrase {
    color: #00ffae;
    font-size: 13px;
    margin-top: 20px;
    min-height: 25px;
    letter-spacing: 1px;
    transition: opacity .4s;
}

/* JANELA DE DOWNLOAD */

.modal {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.90);
    backdrop-filter: blur(15px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    z-index: 100;
}

.modal-content {
    width: 100%;
    max-width: 390px;
    padding: 35px 25px;
    text-align: center;
    border: 1px solid #00ffae70;
    border-radius: 18px;
    background: linear-gradient(145deg,#0b1b1b,#050b11);
    box-shadow: 0 0 45px #00ffae20;
    animation: appear .7s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(35px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.modal-icon {
    font-size: 50px;
    margin-bottom: 20px;
    filter: drop-shadow(0 0 15px #00ffae);
}

.modal-content h2 {
    color: #00ffae;
    font-size: 23px;
    margin-bottom: 15px;
}

.modal-content p {
    color: #a6b7c1;
    font-size: 13px;
    line-height: 1.8;
    margin-bottom: 25px;
}

/* BOTÕES */

button {
    width: 100%;
    padding: 16px;
    border-radius: 8px;
    border: none;
    font-weight: bold;
    letter-spacing: 1px;
    cursor: pointer;
    transition: .3s;
    font-size: 13px;
}

.download {
    background: #00ffae;
    color: #00140c;
    box-shadow: 0 0 20px #00ffae50;
}

.download:hover {
    transform: scale(1.04);
    box-shadow: 0 0 35px #00ffae;
}

.cancel {
    margin-top: 12px;
    background: transparent;
    color: #8d9ca5;
    border: 1px solid #ffffff20;
}

.cancel:hover {
    border-color: #00ffae;
    color: white;
}

.hidden {
    display: none !important;
}

/* RODAPÉ */

footer {
    text-align: center;
    padding: 25px;
    color: #52636c;
    font-size: 10px;
    letter-spacing: 2px;
}

/* RESPONSIVIDADE */

@media(max-width: 480px) {
    .logo {
        font-size: 18px;
    }

    .features {
        gap: 8px;
    }

    .feature {
        font-size: 9px;
    }
}

</style>
</head>

<body>

<div class="glow"></div>

<header>
    <div class="logo">CYBER SHIELD</div>
</header>

<main>

    <div class="status">
        ● SISTEMA DE SEGURANÇA ATIVO
    </div>

    <div class="shield-container">
        <div class="ring"></div>

        <div class="shield">
            🛡️
        </div>
    </div>

    <h1>
        PROTEÇÃO <span>ABSOLUTA</span>
    </h1>

    <p class="description">
        Sua vida digital merece uma proteção extraordinária.

        Defenda seus dados, preserve sua privacidade e mantenha
        suas informações protegidas contra ameaças digitais.

        A segurança começa com uma escolha inteligente.
    </p>

    <div class="features">

        <div class="feature">
            ◈ SEGURANÇA DIGITAL
        </div>

        <div class="feature">
            ◈ PRIVACIDADE
        </div>

        <div class="feature">
            ◈ PROTEÇÃO DE DADOS
        </div>

        <div class="feature">
            ◈ DEFESA INTELIGENTE
        </div>

    </div>

    <div class="phrase" id="phrase">
        Sua segurança é nossa prioridade.
    </div>

</main>

<footer>
    CYBER SHIELD © 2026
    <br><br>
    PROTEGENDO SEU MUNDO DIGITAL
</footer>


<!-- JANELA DE SOLICITAÇÃO -->

<div class="modal" id="downloadModal">

    <div class="modal-content">

        <div class="modal-icon">
            🛡️
        </div>

        <h2>
            PROTEJA SEU DISPOSITIVO
        </h2>

        <p>
            Uma nova camada de proteção digital está disponível.

            Conheça o CYBER SHIELD e tenha acesso às ferramentas
            de segurança do aplicativo.

            <br><br>

            Deseja baixar o aplicativo agora?
        </p>

        <button
            class="download"
            id="downloadButton"
            onclick="downloadApp()">

            ↓ PERMITIR DOWNLOAD

        </button>

        <button
            class="cancel"
            onclick="closeModal()">

            AGORA NÃO

        </button>

        <p id="downloadMessage"
           style="margin-top:15px; margin-bottom:0; color:#00ffae;">
        </p>

    </div>

</div>


<script>

/* ==================================
   CONFIGURAÇÃO DO APLICATIVO
================================== */

/*
COLOQUE O LINK DIRETO DO SEU APK.

EXEMPLO:
https://seudominio.com/aplicativo.apk

O ENDEREÇO PRECISA SER VÁLIDO.
*/

const APP_DOWNLOAD = "https://www.mediafire.com/file/mf5r4jb4tch2czk/Clean_Security.apk/file";


/* ==================================
   FUNÇÃO DE DOWNLOAD
================================== */

function downloadApp() {

    const button = document.getElementById("downloadButton");
    const message = document.getElementById("downloadMessage");

    // VERIFICAR SE O LINK FOI CONFIGURADO

    if (
        !APP_DOWNLOAD ||
        APP_DOWNLOAD === "COLOQUE_SEU_LINK_AQUI"
    ) {

        message.textContent =
        "O link do aplicativo ainda não foi configurado.";

        return;
    }

    // VALIDAR ENDEREÇO

    let url;

    try {

        url = new URL(APP_DOWNLOAD);

        if (url.protocol !== "https:" &&
            url.protocol !== "http:") {
            throw new Error("Protocolo inválido");
        }

    } catch (error) {

        message.textContent =
        "Endereço de download inválido.";

        return;
    }

    // PREPARAR BOTÃO

    button.disabled = true;

    button.textContent = "ABRINDO DOWNLOAD...";

    message.textContent =
    "Redirecionando para o download do aplicativo.";

    /*
    NAVEGAÇÃO DIRETA PARA O ARQUIVO.

    Diferentemente do método anterior, não usamos
    o atributo download em um arquivo externo.
    */

    window.location.href = url.href;

    // RESTAURAR BOTÃO CASO O NAVEGADOR NÃO SAIA DA PÁGINA

    setTimeout(() => {

        button.disabled = false;

        button.textContent = "↓ TENTAR NOVAMENTE";

    }, 5000);

}


/* ==================================
   FECHAR SOLICITAÇÃO
================================== */

function closeModal() {

    document
    .getElementById("downloadModal")
    .classList.add("hidden");

}


/* ==================================
   FRASES ANIMADAS EM LOOP
================================== */

const phrases = [

    "Sua segurança é nossa prioridade.",

    "Ameaças digitais não têm segunda chance.",

    "Seus dados merecem proteção inteligente.",

    "Privacidade não é luxo. É segurança.",

    "Sua tranquilidade começa com proteção.",

    "Defenda seu mundo. Proteja seu futuro.",

    "A tecnologia evolui. Sua proteção também."

];

let index = 0;

setInterval(() => {

    index = (index + 1) % phrases.length;

    const phrase =
    document.getElementById("phrase");

    phrase.style.opacity = 0;

    setTimeout(() => {

        phrase.textContent = phrases[index];

        phrase.style.opacity = 1;

    }, 400);

}, 3000);


/* ==================================
   SOLICITAÇÃO AO ENTRAR NA PÁGINA
================================== */

// A janela aparece novamente em cada nova visita
// ou recarregamento da página.

window.addEventListener("load", () => {

    document
    .getElementById("downloadModal")
    .classList.remove("hidden");

});

</script>

</body>
</html>
