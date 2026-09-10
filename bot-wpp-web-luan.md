// ==UserScript==
// @name        WhatsApp Web - Mensagem Aleatória
// @namespace   whatsapp-random-message
// @version     1.0
// @description Sorteia mensagens sem repetir, cola no WhatsApp Web e controla intervalos.
// @match       https://web.whatsapp.com/*
// @grant       none
// ==/UserScript==

(function () {
    'use strict';

    // ==========================================================
    // COLOQUE SUAS 5 MENSAGENS AQUI
    // ==========================================================

    const MENSAGENS = [
        `Oi, tudo bem? Espero que sua semana esteja ótima! Queria te pedir uma opinião rápida sobre política aqui no RJ. Você tem acompanhado o trabalho do candidato a Deputado Federal Luan Lennon 1️⃣1️⃣8️⃣8️⃣? O que você tem achado das propostas dele?`,

        `Oie! Tudo bem? Me diz uma coisa, você já ouviu falar nas bandeiras que o candidato a Deputado Federal Luan Lennon 1️⃣1️⃣8️⃣8️⃣ está levantando? Queria saber se o nome dele já chegou por aí na sua roda de conversa.`,

        `Oie, tudo bem? Me ajuda aqui rapidinho com uma dúvida: você já conhece as propostas do candidato a Deputado Federal Luan Lennon 1️⃣1️⃣8️⃣8️⃣ para a Câmara Federal? Me responde aqui se sim ou não, por favor!`,

        `Oi, tudo bem? Passando para trocar uma ideia rápida. Você já teve a oportunidade de conhecer o projeto do candidato a Deputado Federal Luan Lennon 1️⃣1️⃣8️⃣8️⃣? Como você vê essa renovação para o RJ?`,

        `Oie! Tudo bem por aí? Queria te fazer uma pergunta rápida: o que você acha das propostas do candidato a Deputado Federal Luan Lennon 1️⃣1️⃣8️⃣8️⃣? Chegou a ver alguma coisa sobre ele por aí?`
    ];

    // ==========================================================
    // CONFIGURAÇÕES
    // ==========================================================

    const TEMPO_ENTRE_MENSAGENS = 10; // segundos
    const TEMPO_SESSAO = 30 * 60;     // 30 minutos
    const TEMPO_PAUSA = 10 * 60;      // 10 minutos

    let ultimaMensagem = -1;
    let bloqueadoAte = 0;

    let inicioSessao =
        Number(localStorage.getItem('botInicioSessao')) || Date.now();

    let pausaAte =
        Number(localStorage.getItem('botPausaAte')) || 0;

    // ==========================================================
    // CRIA PAINEL
    // ==========================================================

    function criarPainel() {

        if (document.getElementById('bot-whatsapp-painel')) {
            return;
        }

        const painel = document.createElement('div');

        painel.id = 'bot-whatsapp-painel';

        painel.style.position = 'fixed';
        painel.style.top = '10px';
        painel.style.left = '50%';
        painel.style.transform = 'translateX(-50%)';
        painel.style.zIndex = '999999';
        painel.style.background = '#111b21';
        painel.style.color = '#ffffff';
        painel.style.padding = '8px 12px';
        painel.style.borderRadius = '12px';
        painel.style.display = 'flex';
        painel.style.alignItems = 'center';
        painel.style.gap = '10px';
        painel.style.boxShadow = '0 4px 15px rgba(0,0,0,.35)';
        painel.style.fontFamily =
            '-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif';

        // BOTÃO PRINCIPAL

        const botao = document.createElement('button');

        botao.id = 'bot-sortear';

        botao.innerHTML = '🎲 Sortear mensagem';

        botao.style.background = '#00a884';
        botao.style.border = 'none';
        botao.style.color = '#ffffff';
        botao.style.fontWeight = '600';
        botao.style.padding = '8px 14px';
        botao.style.borderRadius = '8px';
        botao.style.cursor = 'pointer';
        botao.style.fontSize = '14px';

        // STATUS

        const status = document.createElement('span');

        status.id = 'bot-status';

        status.style.fontSize = '12px';
        status.style.minWidth = '145px';

        painel.appendChild(botao);
        painel.appendChild(status);

        document.body.appendChild(painel);

        botao.addEventListener('click', executarSorteio);
    }

    // ==========================================================
    // SORTEIA SEM REPETIR
    // ==========================================================

    function sortearMensagem() {

        const validas = MENSAGENS
            .map((texto, indice) => ({
                texto: texto.trim(),
                indice
            }))
            .filter(item =>
                item.texto &&
                !item.texto.startsWith('MENSAGEM ')
            );

        if (validas.length === 0) {
            alert('Preencha pelo menos uma mensagem no código.');
            return null;
        }

        if (validas.length === 1) {
            ultimaMensagem = validas[0].indice;
            return validas[0].texto;
        }

        let escolhida;

        do {

            escolhida =
                validas[
                    Math.floor(Math.random() * validas.length)
                ];

        } while (
            escolhida.indice === ultimaMensagem
        );

        ultimaMensagem = escolhida.indice;

        return escolhida.texto;
    }

    // ==========================================================
    // PROCURA CAMPO DE MENSAGEM DO WHATSAPP
    // ==========================================================

    function encontrarCampoMensagem() {

        const campos = Array.from(
            document.querySelectorAll(
                'footer div[contenteditable="true"]'
            )
        );

        if (campos.length) {
            return campos[campos.length - 1];
        }

        const todos = Array.from(
            document.querySelectorAll(
                'div[contenteditable="true"]'
            )
        );

        return todos.find(elemento => {
            const rect = elemento.getBoundingClientRect();

            return (
                rect.width > 200 &&
                rect.top > window.innerHeight * 0.6
            );
        });
    }

    // ==========================================================
    // INSERE TEXTO
    // ==========================================================

    function inserirMensagem(texto) {

        const campo = encontrarCampoMensagem();

        if (!campo) {

            alert(
                'Abra uma conversa do WhatsApp antes de sortear a mensagem.'
            );

            return false;
        }

        campo.focus();

        const selection = window.getSelection();
        const range = document.createRange();

        range.selectNodeContents(campo);

        selection.removeAllRanges();
        selection.addRange(range);

        try {

            document.execCommand(
                'insertText',
                false,
                texto
            );

        } catch (erro) {

            campo.textContent = texto;

            campo.dispatchEvent(
                new InputEvent('input', {
                    bubbles: true,
                    inputType: 'insertText',
                    data: texto
                })
            );
        }

        const novoRange =
            document.createRange();

        novoRange.selectNodeContents(campo);
        novoRange.collapse(false);

        selection.removeAllRanges();
        selection.addRange(novoRange);

        campo.dispatchEvent(
            new Event('input', {
                bubbles: true
            })
        );

        return true;
    }

    // ==========================================================
    // CONTROLE DA SESSÃO
    // ==========================================================

    function verificarSessao() {

        const agora = Date.now();

        if (pausaAte > agora) {

            return {
                liberado: false,
                tipo: 'pausa',
                restante:
                    Math.ceil(
                        (pausaAte - agora) / 1000
                    )
            };
        }

        if (pausaAte && agora >= pausaAte) {

            pausaAte = 0;
            inicioSessao = agora;

            localStorage.removeItem('botPausaAte');

            localStorage.setItem(
                'botInicioSessao',
                inicioSessao
            );
        }

        if (
            agora - inicioSessao >=
            TEMPO_SESSAO * 1000
        ) {

            pausaAte =
                agora +
                TEMPO_PAUSA * 1000;

            localStorage.setItem(
                'botPausaAte',
                pausaAte
            );

            return {
                liberado: false,
                tipo: 'pausa',
                restante: TEMPO_PAUSA
            };
        }

        return {
            liberado: true,
            restanteSessao:
                TEMPO_SESSAO -
                Math.floor(
                    (agora - inicioSessao) /
                    1000
                )
        };
    }

    // ==========================================================
    // CLIQUE DO BOTÃO
    // ==========================================================

    function executarSorteio() {

        const agora = Date.now();

        const sessao =
            verificarSessao();

        if (!sessao.liberado) {

            alert(
                'Sessão pausada. Aguarde o tempo indicado no painel.'
            );

            return;
        }

        if (bloqueadoAte > agora) {
            return;
        }

        const mensagem =
            sortearMensagem();

        if (!mensagem) {
            return;
        }

        const inseriu =
            inserirMensagem(mensagem);

        if (!inseriu) {
            return;
        }

        bloqueadoAte =
            Date.now() +
            TEMPO_ENTRE_MENSAGENS * 1000;
    }

    // ==========================================================
    // FORMATA TEMPO
    // ==========================================================

    function formatarTempo(segundos) {

        segundos =
            Math.max(
                0,
                Math.floor(segundos)
            );

        const minutos =
            Math.floor(segundos / 60);

        const segundosRestantes =
            segundos % 60;

        return (
            String(minutos).padStart(2, '0') +
            ':' +
            String(segundosRestantes).padStart(2, '0')
        );
    }

    // ==========================================================
    // ATUALIZA PAINEL
    // ==========================================================

    function atualizarPainel() {

        criarPainel();

        const status =
            document.getElementById(
                'bot-status'
            );

        const botao =
            document.getElementById(
                'bot-sortear'
            );

        if (!status || !botao) {
            return;
        }

        const agora = Date.now();

        const sessao =
            verificarSessao();

        if (!sessao.liberado) {

            botao.disabled = true;

            botao.style.background =
                '#54656f';

            botao.style.cursor =
                'not-allowed';

            status.innerHTML =
                '🔒 Pausa: ' +
                formatarTempo(
                    sessao.restante
                );

            return;
        }

        if (bloqueadoAte > agora) {

            const restante =
                Math.ceil(
                    (bloqueadoAte - agora) /
                    1000
                );

            botao.disabled = true;

            botao.style.background =
                '#54656f';

            botao.style.cursor =
                'not-allowed';

            botao.innerHTML =
                '⏱ Aguarde ' +
                restante +
                's';

        } else {

            botao.disabled = false;

            botao.style.background =
                '#00a884';

            botao.style.cursor =
                'pointer';

            botao.innerHTML =
                '🎲 Sortear mensagem';
        }

        status.innerHTML =
            '🕐 Sessão: ' +
            formatarTempo(
                sessao.restanteSessao
            );
    }

    // ==========================================================
    // INICIALIZA
    // ==========================================================

    const observador =
        new MutationObserver(() => {

            if (
                document.body &&
                !document.getElementById(
                    'bot-whatsapp-painel'
                )
            ) {
                criarPainel();
            }

        });

    observador.observe(
        document.documentElement,
        {
            childList: true,
            subtree: true
        }
    );

    setInterval(
        atualizarPainel,
        500
    );

    setTimeout(
        atualizarPainel,
        3000
    );

})();