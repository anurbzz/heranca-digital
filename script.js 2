// ======================================
// HERANÇA DIGITAL E INVENTÁRIO
// Assistente Digital do projeto
// ======================================


// ---------- PROGRESSO DO INVENTÁRIO ----------

function updateProgress() {
    const checkboxes = document.querySelectorAll("#checklist input");
    const checked = document.querySelectorAll("#checklist input:checked");

    const total = checkboxes.length;
    const completed = checked.length;

    const percentage = total > 0
        ? (completed / total) * 100
        : 0;

    const progressBar = document.getElementById("progressBar");
    const progressText = document.getElementById("progressText");

    if (progressBar) {
        progressBar.style.width = percentage + "%";
    }

    if (progressText) {
        progressText.textContent =
            `${completed} de ${total} itens concluídos`;
    }
}


// Atualiza o progresso quando um item é marcado
document.addEventListener("DOMContentLoaded", function () {
    const checkboxes = document.querySelectorAll("#checklist input");

    checkboxes.forEach(function (checkbox) {
        checkbox.addEventListener("change", updateProgress);
    });

    updateProgress();

    // Fecha o menu ao clicar em um link
    const links = document.querySelectorAll("#mainNav a");

    links.forEach(function (link) {
        link.addEventListener("click", function () {
            const nav = document.getElementById("mainNav");

            if (nav) {
                nav.classList.remove("active");
            }
        });
    });
});


// ---------- NAVEGAÇÃO ----------

function startInventory() {
    const inventory = document.getElementById("inventario");

    if (inventory) {
        inventory.scrollIntoView({
            behavior: "smooth"
        });
    }
}


// ---------- ABRIR E FECHAR CHAT ----------

function openChat() {
    const overlay = document.getElementById("chatOverlay");

    if (overlay) {
        overlay.classList.add("open");
    }
}

function closeChat(event) {
    const overlay = document.getElementById("chatOverlay");

    if (!overlay) return;

    if (!event || event.target === overlay) {
        overlay.classList.remove("open");
    }
}


// ---------- BOTÕES DE SUGESTÃO ----------

function ask(text) {
    const input = document.getElementById("chatInput");

    if (!input) return;

    input.value = text;

    sendMessage({
        preventDefault: function () {}
    });
}


// ---------- ENVIO DE MENSAGENS ----------

function sendMessage(event) {
    event.preventDefault();

    const input = document.getElementById("chatInput");
    const text = input.value.trim();

    if (!text) return;

    addMessage(text, "user");

    input.value = "";

    // Indicador de que o assistente está respondendo
    const typing = addMessage("Digitando...", "bot");

    if (typing) {
        typing.classList.add("typing");
    }

    setTimeout(function () {
        if (typing) {
            typing.remove();
        }

        const answer = botAnswer(text);
        addMessage(answer, "bot");

    }, 700);
}


// ---------- ADICIONAR MENSAGENS ----------

function addMessage(text, type) {
    const messages = document.getElementById("messages");

    if (!messages) return null;

    const message = document.createElement("div");

    message.className = "message " + type;
    message.textContent = text;

    messages.appendChild(message);

    messages.scrollTop = messages.scrollHeight;

    return message;
}


// ---------- IDENTIFICAR A PERGUNTA ----------

function normalizeText(text) {
    return text
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .trim();
}


// ---------- RESPOSTAS DO ASSISTENTE ----------

function botAnswer(question) {
    const text = normalizeText(question);

    // SAUDAÇÕES
    if (
        text.includes("oi") ||
        text.includes("ola") ||
        text.includes("bom dia") ||
        text.includes("boa tarde") ||
        text.includes("boa noite")
    ) {
        return "Olá! Seja bem-vindo ao Assistente Digital! Posso ajudar com informações sobre herança digital, inventário, privacidade e o funcionamento do nosso site. O que você gostaria de saber?";
    }

    // HERANÇA DIGITAL
    if (
        text.includes("heranca digital") ||
        text.includes("heranca") ||
        text.includes("bens digitais")
    ) {
        return "Herança digital é o conjunto de bens, informações e conteúdos digitais que uma pessoa deixa após seu falecimento. Isso pode incluir contas em redes sociais, e-mails, fotos, arquivos armazenados na nuvem, jogos e outros serviços digitais.";
    }

    // INVENTÁRIO DIGITAL
    if (
        text.includes("inventario") ||
        text.includes("organizar os bens") ||
        text.includes("organizar contas")
    ) {
        return "O inventário digital é uma forma de identificar e organizar os bens e as contas digitais de uma pessoa. Nosso site oferece um checklist para ajudar nessa organização, facilitando a identificação dos serviços e conteúdos digitais importantes.";
    }

    // TESTAMENTO
    if (
        text.includes("testamento") ||
        text.includes("deixar registrado") ||
        text.includes("deixar meus bens")
    ) {
        return "O testamento é um documento utilizado para registrar a vontade de uma pessoa sobre a destinação de seus bens. Quando o assunto envolve patrimônio digital, é importante buscar orientação jurídica para entender as possibilidades e os limites legais.";
    }

    // PRIVACIDADE E SEGURANÇA
    if (
        text.includes("privacidade") ||
        text.includes("seguranca") ||
        text.includes("dados pessoais") ||
        text.includes("lgpd") ||
        text.includes("documentos") ||
        text.includes("senha")
    ) {
        return "A privacidade é muito importante! Nosso site não solicita login nem armazena documentos pessoais dos usuários. Evite compartilhar senhas, CPF, dados bancários ou documentos no checklist e na conversa com o assistente.";
    }

    // FUNCIONAMENTO DO SITE
    if (
        text.includes("como funciona o site") ||
        text.includes("funcionamento") ||
        text.includes("sobre o site") ||
        text.includes("projeto")
    ) {
        return "Nosso site é um projeto acadêmico sobre Herança Digital e Inventário. Ele oferece informações gerais sobre o tema, um checklist para ajudar na organização de bens digitais e um assistente para responder dúvidas comuns.";
    }

    // CHECKLIST
    if (
        text.includes("checklist") ||
        text.includes("lista") ||
        text.includes("marcar os itens")
    ) {
        return "O checklist ajuda a organizar diferentes categorias de bens digitais, como contas de e-mail, redes sociais, armazenamento em nuvem, assinaturas, fotos, arquivos e jogos. Você pode marcar os itens conforme realiza sua organização.";
    }

    // REDES SOCIAIS
    if (
        text.includes("rede social") ||
        text.includes("instagram") ||
        text.includes("facebook") ||
        text.includes("tiktok")
    ) {
        return "As redes sociais fazem parte da herança digital. Cada plataforma possui suas próprias regras para contas de pessoas falecidas, incluindo opções de memorialização ou solicitação de encerramento da conta.";
    }

    // E-MAIL
    if (
        text.includes("email") ||
        text.includes("e-mail")
    ) {
        return "As contas de e-mail podem conter informações importantes, como mensagens, arquivos e registros de serviços. É interessante identificar quais contas existem e consultar as regras de cada provedor para situações de falecimento.";
    }

    // ARMAZENAMENTO EM NUVEM
    if (
        text.includes("nuvem") ||
        text.includes("google drive") ||
        text.includes("icloud") ||
        text.includes("arquivos")
    ) {
        return "Os serviços de armazenamento em nuvem podem guardar fotos, documentos e outros arquivos digitais. Eles também devem ser considerados na organização da herança digital.";
    }

    // ASSINATURAS
    if (
        text.includes("assinatura") ||
        text.includes("servicos") ||
        text.includes("cobranca")
    ) {
        return "Assinaturas digitais podem gerar cobranças recorrentes. É importante identificar serviços ativos e verificar com cada empresa quais são os procedimentos disponíveis após o falecimento do titular.";
    }

    // FOTOS E JOGOS
    if (
        text.includes("fotos") ||
        text.includes("jogos") ||
        text.includes("games")
    ) {
        return "Fotos, arquivos e jogos podem fazer parte do patrimônio digital. A possibilidade de acesso, transferência ou encerramento depende das regras de cada plataforma e da legislação aplicável.";
    }

    // FALECIMENTO
    if (
        text.includes("falecimento") ||
        text.includes("morte") ||
        text.includes("pessoa faleceu") ||
        text.includes("pessoa morreu")
    ) {
        return "Quando uma pessoa falece, familiares podem precisar organizar informações sobre suas contas e seus bens digitais. Cada serviço possui regras próprias, por isso é importante consultar os canais oficiais das plataformas e buscar orientação jurídica quando necessário.";
    }

    // DÍVIDAS
    if (
        text.includes("divida") ||
        text.includes("dividas") ||
        text.includes("debito")
    ) {
        return "Alguns serviços digitais podem estar associados a pagamentos e cobranças. É importante identificar essas obrigações e buscar orientação jurídica para entender como elas devem ser tratadas no processo de inventário.";
    }

    // AJUDA
    if (
        text.includes("ajuda") ||
        text.includes("o que voce faz") ||
        text.includes("o que pode fazer")
    ) {
        return "Posso explicar o que é herança digital, como funciona o inventário, o objetivo do checklist, questões de privacidade e o funcionamento do nosso projeto. Pode enviar sua dúvida!";
    }

    // AGRADECIMENTO
    if (
        text.includes("obrigado") ||
        text.includes("obrigada") ||
        text.includes("valeu")
    ) {
        return "Por nada! Espero ter ajudado. Se tiver outra dúvida sobre herança digital e inventário, estou à disposição!";
    }

    // RESPOSTA PADRÃO
    return "Ainda não tenho uma resposta específica para essa pergunta. Posso ajudar com informações sobre herança digital, inventário, testamento, privacidade, redes sociais e organização de bens digitais. Tente perguntar sobre um desses assuntos!";
}


// ---------- MENU RESPONSIVO ----------

function toggleMenu() {
    const nav = document.getElementById("mainNav");

    if (nav) {
        nav.classList.toggle("active");
    }
}
