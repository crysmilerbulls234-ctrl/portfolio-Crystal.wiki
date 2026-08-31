(function () {
  'use strict';

  // ============================================================
  // INJECTJS — CADASTRO RÁPIDO NEUTRO
  // Versão coringa para ambiente de TESTE / PROTÓTIPO
  //
  // COMO USAR:
  //
  // Coloque os dados dentro de RAW neste formato:
  //
  // NOME COMPLETO|EMAIL|DATA NASCIMENTO|TELEFONE|CPF
  //
  // Exemplo:
  //
  // JOAO DA SILVA|joao@teste.com|01/01/1990|21999999999|00000000000
  // MARIA DE SOUZA|maria@teste.com|15/05/1985|21888888888|00000000000
  //
  // Se algum dado estiver faltando:
  // deixe o espaço vazio entre os |
  //
  // Exemplo:
  //
  // JOAO DA SILVA|joao@teste.com|01/01/1990||
  //
  // ============================================================


  // ============================================================
  // DADOS
  // ============================================================

  const RAW = String.raw`

`;


  // ============================================================
  // CONFIGURAÇÕES
  // ============================================================

  const CONFIG = {

    // DDD usado para telefones sintéticos
    dddPadrao: '21',

    // Preenche identificador sintético quando CPF estiver vazio
    preencherCpfSinteticoQuandoFaltar: true,

    // Gerar data quando estiver faltando
    preencherNascimentoQuandoFaltar: true,

    // Gerar telefone quando estiver faltando
    preencherTelefoneQuandoFaltar: true,

    // Marcar caixas automaticamente
    marcarCheckboxes: true,

    // Quantidade de caixas a marcar
    quantidadeCheckboxes: 3,

    // Esconder quem já foi utilizado
    esconderUsados: true,

    // Nome do armazenamento local
    storageKey: 'injectjs_cadastro_neutro_v1',

    // Posição do painel
    painelTop: '70px',

    painelRight: '20px'

  };


  // ============================================================
  // CONTATO ATUAL
  // ============================================================

  let CONTATO_ATUAL = null;


  // ============================================================
  // NORMALIZAÇÃO
  // ============================================================

  function normalize(texto) {

    return (texto || '')
      .replace(/\s+/g, ' ')
      .replace(/^\./, '')
      .trim();

  }


  function digits(texto) {

    return (texto || '')
      .replace(/\D/g, '');

  }


  function isDate(texto) {

    return /^\d{2}\/\d{2}\/\d{4}$/
      .test(
        (texto || '').trim()
      );

  }


  function looksPhone(texto) {

    const d =
      digits(texto);


    return (
      d.length >= 10 &&
      d.length <= 13
    );

  }


  // ============================================================
  // NÚMERO ALEATÓRIO
  // ============================================================

  function randomInt(min, max) {

    const array =
      new Uint32Array(1);


    crypto.getRandomValues(
      array
    );


    return (
      min +
      (
        array[0] %
        (
          max -
          min +
          1
        )
      )
    );

  }


  // ============================================================
  // DATA SINTÉTICA
  // ============================================================

  function randomBirthDate() {

    const hoje =
      new Date();


    const ano =
      hoje.getFullYear() -
      randomInt(
        18,
        70
      );


    const mes =
      randomInt(
        1,
        12
      );


    const maxDia =
      new Date(
        ano,
        mes,
        0
      )
        .getDate();


    const dia =
      randomInt(
        1,
        maxDia
      );


    return (
      String(dia)
        .padStart(
          2,
          '0'
        )
      +
      '/'
      +
      String(mes)
        .padStart(
          2,
          '0'
        )
      +
      '/'
      +
      ano
    );

  }


  // ============================================================
  // TELEFONE SINTÉTICO
  // ============================================================

  function randomPhone() {

    const numero =
      String(
        randomInt(
          10000000,
          99999999
        )
      );


    return (
      CONFIG.dddPadrao +
      '9' +
      numero
    );

  }


  // ============================================================
  // IDENTIFICADOR CPF DE TESTE
  //
  // Propositalmente sintético.
  // Caso seu protótipo valide CPF matematicamente,
  // configure o ambiente de testes para aceitar sua faixa de teste.
  // ============================================================

  function syntheticCpf(index) {

    return (
      '999' +
      String(index + 1)
        .padStart(
          8,
          '0'
        )
    );

  }


  // ============================================================
  // EMBARALHAR TEXTO
  // ============================================================

  function secureShuffle(texto) {

    const caracteres =
      [...texto];


    for (
      let i =
        caracteres.length - 1;

      i > 0;

      i--
    ) {

      const j =
        randomInt(
          0,
          i
        );


      [
        caracteres[i],
        caracteres[j]
      ] = [
        caracteres[j],
        caracteres[i]
      ];

    }


    return caracteres.join('');

  }


  // ============================================================
  // GERADOR DE SENHA
  //
  // Regras:
  // - Maiúscula
  // - Minúscula
  // - Número
  // - Especial
  // - 14 caracteres
  // - Evita sequências simples
  // ============================================================

  function generatePassword() {

    const upper =
      'ABCDEFGHJKLMNPQRSTUVWXYZ';


    const lower =
      'abcdefghijkmnopqrstuvwxyz';


    const nums =
      '23456789';


    const spec =
      '!@#$%&*?_-';


    const all =
      upper +
      lower +
      nums +
      spec;


    let senha = '';


    do {

      senha =
        upper[
          randomInt(
            0,
            upper.length - 1
          )
        ]
        +
        lower[
          randomInt(
            0,
            lower.length - 1
          )
        ]
        +
        nums[
          randomInt(
            0,
            nums.length - 1
          )
        ]
        +
        spec[
          randomInt(
            0,
            spec.length - 1
          )
        ];


      while (
        senha.length < 14
      ) {

        senha +=
          all[
            randomInt(
              0,
              all.length - 1
            )
          ];

      }


      senha =
        secureShuffle(
          senha
        );


    } while (

      /abc|bcd|cde|def|qwe|wer|ert|123|234|345|456|567|678|789/i
        .test(
          senha
        )

    );


    return senha;

  }


  // ============================================================
  // LER BASE
  // ============================================================

  function parseContacts() {

    return RAW
      .split('\n')
      .map(
        linha =>
          linha.trim()
      )
      .filter(Boolean)
      .map(
        (
          linha,
          index
        ) => {

          const colunas =
            linha
              .split('|')
              .map(
                normalize
              );


          let [
            nomeCompleto = '',
            email = '',
            nascimento = '',
            telefone = '',
            cpf = ''
          ] = colunas;


          // ====================================================
          // NOME
          // ====================================================

          if (
            !nomeCompleto
          ) {

            nomeCompleto =
              'USUARIO TESTE ' +
              String(
                index + 1
              )
                .padStart(
                  3,
                  '0'
                );

          }


          // ====================================================
          // DATA
          // ====================================================

          if (
            !isDate(
              nascimento
            )
          ) {

            if (
              CONFIG
                .preencherNascimentoQuandoFaltar
            ) {

              nascimento =
                randomBirthDate();

            }

            else {

              nascimento = '';

            }

          }


          // ====================================================
          // TELEFONE
          // ====================================================

          if (
            telefone
          ) {

            telefone =
              digits(
                telefone
              );

          }


          if (
            !looksPhone(
              telefone
            )
          ) {

            if (
              CONFIG
                .preencherTelefoneQuandoFaltar
            ) {

              telefone =
                randomPhone();

            }

            else {

              telefone = '';

            }

          }


          // ====================================================
          // CPF
          // ====================================================

          cpf =
            digits(
              cpf
            );


          if (
            !cpf &&
            CONFIG
              .preencherCpfSinteticoQuandoFaltar
          ) {

            cpf =
              syntheticCpf(
                index
              );

          }


          // ====================================================
          // NOME / SOBRENOME
          // ====================================================

          const partes =
            nomeCompleto
              .split(/\s+/)
              .filter(Boolean);


          const nome =
            partes.shift() ||
            'Teste';


          const sobrenome =
            partes.join(' ') ||
            'Usuario';


          return {

            index,

            fullName:
              nomeCompleto,

            firstName:
              nome,

            lastName:
              sobrenome,

            email,

            birth:
              nascimento,

            phone:
              telefone,

            cpf,

            generatedPassword:
              ''

          };

        }
      );

  }


  const CONTACTS =
    parseContacts();


  // ============================================================
  // CONTROLE DE USADOS
  // ============================================================

  function pegarUsados() {

    try {

      return JSON.parse(
        localStorage.getItem(
          CONFIG.storageKey
        )
        ||
        '[]'
      );

    }

    catch (erro) {

      return [];

    }

  }


  function salvarUsados(lista) {

    localStorage.setItem(
      CONFIG.storageKey,
      JSON.stringify(
        lista
      )
    );

  }


  function contatoId(person) {

    return (
      person.email ||
      (
        person.fullName +
        '_' +
        person.index
      )
    );

  }


  function estaUsado(person) {

    return pegarUsados()
      .includes(
        contatoId(
          person
        )
      );

  }


  function marcarComoUsado(person) {

    if (
      !person
    ) {

      return;

    }


    const usados =
      pegarUsados();


    const id =
      contatoId(
        person
      );


    if (
      !usados.includes(
        id
      )
    ) {

      usados.push(
        id
      );


      salvarUsados(
        usados
      );

    }

  }


  // ============================================================
  // RESET
  // ============================================================

  function resetarHistorico() {

    localStorage.removeItem(
      CONFIG.storageKey
    );


    CONTATO_ATUAL =
      null;


    createPanel();

  }


  // Também funciona pelo console:
  //
  // resetarInjectJS()

  window.resetarInjectJS =
    resetarHistorico;


  // ============================================================
  // INPUTS
  // ============================================================

  function allInputs() {

    return [
      ...document.querySelectorAll(
        'input'
      )
    ];

  }


  // ============================================================
  // LOCALIZAR CAMPO
  // ============================================================

  function findInput(candidates) {

    const termos =
      candidates.map(
        item =>
          item
            .toLowerCase()
            .trim()
      );


    const inputs =
      allInputs();


    // ==========================================================
    // 1 — PLACEHOLDER EXATO
    // ==========================================================

    for (
      const termo
      of termos
    ) {

      const encontrado =
        inputs.find(
          input =>

            (
              input.getAttribute(
                'placeholder'
              )
              ||
              ''
            )
              .trim()
              .toLowerCase()
            ===
            termo

        );


      if (
        encontrado
      ) {

        return encontrado;

      }

    }


    // ==========================================================
    // 2 — NAME / ID / PLACEHOLDER / AUTOCOMPLETE
    // ==========================================================

    for (
      const input
      of inputs
    ) {

      const descricao = [

        input.getAttribute(
          'name'
        ),

        input.getAttribute(
          'id'
        ),

        input.getAttribute(
          'placeholder'
        ),

        input.getAttribute(
          'autocomplete'
        )

      ]
        .filter(Boolean)
        .join(' ')
        .toLowerCase();


      if (
        termos.some(
          termo =>
            descricao.includes(
              termo
            )
        )
      ) {

        return input;

      }

    }


    // ==========================================================
    // 3 — LABEL
    // ==========================================================

    const labels = [
      ...document.querySelectorAll(
        'label'
      )
    ];


    for (
      const label
      of labels
    ) {

      const texto =
        (
          label.innerText ||
          label.textContent ||
          ''
        )
          .trim()
          .toLowerCase();


      if (
        !termos.some(
          termo =>
            texto.includes(
              termo
            )
        )
      ) {

        continue;

      }


      // label for="..."

      if (
        label.htmlFor
      ) {

        const elemento =
          document.getElementById(
            label.htmlFor
          );


        if (
          elemento &&
          elemento.tagName ===
          'INPUT'
        ) {

          return elemento;

        }

      }


      // input dentro do label

      const dentro =
        label.querySelector(
          'input'
        );


      if (
        dentro
      ) {

        return dentro;

      }


      // input próximo ao label

      if (
        label.parentElement
      ) {

        const perto =
          label.parentElement
            .querySelector(
              'input'
            );


        if (
          perto
        ) {

          return perto;

        }

      }

    }


    return null;

  }


  // ============================================================
  // DEFINIR VALOR
  // Compatível com muitos formulários React/Vue/etc.
  // ============================================================

  function setNativeValue(
    input,
    value
  ) {

    if (
      !input
    ) {

      return false;

    }


    if (
      value === undefined ||
      value === null
    ) {

      return false;

    }


    input.focus();


    const prototype =
      Object.getPrototypeOf(
        input
      );


    const descriptor =
      Object
        .getOwnPropertyDescriptor(
          prototype,
          'value'
        );


    if (
      descriptor &&
      descriptor.set
    ) {

      descriptor.set.call(
        input,
        value
      );

    }

    else {

      input.value =
        value;

    }


    [
      'input',
      'change',
      'keyup'
    ]
      .forEach(
        evento => {

          input.dispatchEvent(
            new Event(
              evento,
              {
                bubbles: true
              }
            )
          );

        }
      );


    input.blur();


    return true;

  }


  // ============================================================
  // FORMATAR DATA
  // ============================================================

  function formatDateForInput(
    input,
    data
  ) {

    if (
      !input ||
      !data
    ) {

      return data;

    }


    if (
      input.type ===
      'date' &&
      isDate(
        data
      )
    ) {

      const [
        dia,
        mes,
        ano
      ] =
        data.split('/');


      return (
        ano +
        '-' +
        mes +
        '-' +
        dia
      );

    }


    return data;

  }


  // ============================================================
  // MARCAR CHECKBOXES
  // ============================================================

  function marcarCheckboxes() {

    if (
      !CONFIG
        .marcarCheckboxes
    ) {

      return;

    }


    const checkboxes = [

      ...document.querySelectorAll(
        'input[type="checkbox"]'
      )

    ]
      .filter(
        checkbox =>
          !checkbox.disabled
      );


    checkboxes
      .slice(
        0,
        CONFIG
          .quantidadeCheckboxes
      )
      .forEach(
        checkbox => {

          if (
            !checkbox.checked
          ) {

            checkbox.click();


            checkbox.dispatchEvent(
              new Event(
                'input',
                {
                  bubbles: true
                }
              )
            );


            checkbox.dispatchEvent(
              new Event(
                'change',
                {
                  bubbles: true
                }
              )
            );

          }

        }
      );

  }


  // ============================================================
  // PREENCHER PESSOA
  // ============================================================

  function fillPerson(person) {

    CONTATO_ATUAL =
      person;


    const senha =
      generatePassword();


    person.generatedPassword =
      senha;


    const fields = {

      email:
        findInput([
          'seu email',
          'email',
          'e-mail'
        ]),

      firstName:
        findInput([
          'nome'
        ]),

      lastName:
        findInput([
          'sobrenome'
        ]),

      cpf:
        findInput([
          'cpf'
        ]),

      birth:
        findInput([
          'data de nascimento',
          'nascimento'
        ]),

      phone:
        findInput([
          'celular',
          'telefone'
        ]),

      password:
        findInput([
          'sua senha',
          'senha'
        ]),

      repeatPassword:
        findInput([
          'confirmar sua senha',
          'repetir senha',
          'confirme sua senha'
        ])

    };


    // ==========================================================
    // NOME / SOBRENOME
    // ==========================================================

    const inputs =
      allInputs();


    const nomeExato =
      inputs.find(
        input =>
          (
            input.placeholder ||
            ''
          )
            .trim()
            .toLowerCase()
          ===
          'nome'
      );


    const sobrenomeExato =
      inputs.find(
        input =>
          (
            input.placeholder ||
            ''
          )
            .trim()
            .toLowerCase()
          ===
          'sobrenome'
      );


    if (
      nomeExato
    ) {

      fields.firstName =
        nomeExato;

    }


    if (
      sobrenomeExato
    ) {

      fields.lastName =
        sobrenomeExato;

    }


    // ==========================================================
    // SENHAS
    // ==========================================================

    const passwordInputs =
      inputs.filter(
        input =>
          input.type ===
          'password'
      );


    if (
      passwordInputs.length >= 2
    ) {

      fields.password =
        passwordInputs[0];


      fields.repeatPassword =
        passwordInputs[1];

    }


    // ==========================================================
    // PREENCHIMENTO
    // ==========================================================

    setNativeValue(
      fields.email,
      person.email
    );


    setNativeValue(
      fields.firstName,
      person.firstName
    );


    setNativeValue(
      fields.lastName,
      person.lastName
    );


    setNativeValue(
      fields.cpf,
      person.cpf
    );


    setNativeValue(
      fields.birth,
      formatDateForInput(
        fields.birth,
        person.birth
      )
    );


    setNativeValue(
      fields.phone,
      person.phone
    );


    setNativeValue(
      fields.password,
      senha
    );


    setNativeValue(
      fields.repeatPassword,
      senha
    );


    // ==========================================================
    // CHECKBOXES
    // ==========================================================

    setTimeout(
      marcarCheckboxes,
      250
    );


    // Segunda tentativa
    setTimeout(
      marcarCheckboxes,
      700
    );


    const missing =
      Object
        .entries(
          fields
        )
        .filter(
          ([_, elemento]) =>
            !elemento
        )
        .map(
          ([nome]) =>
            nome
        );


    return {

      senha,

      missing

    };

  }


  // ============================================================
  // CRIAR PAINEL
  // ============================================================

  function createPanel() {

    document
      .getElementById(
        'injectjs-test-panel'
      )
      ?.remove();


    const panel =
      document.createElement(
        'div'
      );


    panel.id =
      'injectjs-test-panel';


    panel.style.cssText = `
      position: fixed;
      top: ${CONFIG.painelTop};
      right: ${CONFIG.painelRight};
      width: 350px;
      max-height: 84vh;
      z-index: 2147483647;
      background: #ffffff;
      border: 1px solid #dddddd;
      border-radius: 14px;
      box-shadow: 0 12px 35px rgba(0,0,0,.25);
      font-family: Arial, sans-serif;
      overflow: hidden;
    `;


    // ==========================================================
    // CABEÇALHO
    // ==========================================================

    const head =
      document.createElement(
        'div'
      );


    head.style.cssText = `
      padding: 13px 14px;
      background: #f7f7f7;
      border-bottom: 1px solid #e5e5e5;
    `;


    const title =
      document.createElement(
        'div'
      );


    title.textContent =
      '⚡ Cadastro rápido';


    title.style.cssText = `
      font-weight: 700;
      font-size: 15px;
      color: #222;
      margin-bottom: 9px;
    `;


    // ==========================================================
    // BUSCA
    // ==========================================================

    const search =
      document.createElement(
        'input'
      );


    search.type =
      'text';


    search.placeholder =
      'Buscar nome ou e-mail...';


    search.style.cssText = `
      box-sizing: border-box;
      width: 100%;
      padding: 9px 10px;
      border: 1px solid #cccccc;
      border-radius: 8px;
      outline: none;
      font-size: 13px;
      background: #ffffff;
    `;


    // ==========================================================
    // CONTADOR
    // ==========================================================

    const info =
      document.createElement(
        'div'
      );


    info.style.cssText = `
      font-size: 11px;
      color: #777777;
      margin-top: 7px;
    `;


    head.append(
      title,
      search,
      info
    );


    // ==========================================================
    // LISTA
    // ==========================================================

    const list =
      document.createElement(
        'div'
      );


    list.style.cssText = `
      max-height: 59vh;
      overflow-y: auto;
      padding: 8px;
    `;


    // ==========================================================
    // STATUS
    // ==========================================================

    const status =
      document.createElement(
        'div'
      );


    status.style.cssText = `
      padding: 9px 12px;
      border-top: 1px solid #eeeeee;
      font-size: 12px;
      color: #555555;
      background: #fafafa;
      min-height: 18px;
    `;


    status.textContent =
      'Selecione o próximo contato.';


    // ==========================================================
    // RODAPÉ
    // ==========================================================

    const footer =
      document.createElement(
        'div'
      );


    footer.style.cssText = `
      padding: 8px;
      background: #f7f7f7;
      border-top: 1px solid #eeeeee;
    `;


    const resetButton =
      document.createElement(
        'button'
      );


    resetButton.type =
      'button';


    resetButton.textContent =
      '↻ Restaurar todos';


    resetButton.style.cssText = `
      width: 100%;
      border: 1px solid #dddddd;
      background: white;
      color: #555555;
      padding: 7px;
      border-radius: 7px;
      cursor: pointer;
      font-size: 11px;
    `;


    resetButton.onclick =
      function () {

        const confirmar =
          confirm(
            'Restaurar todos os contatos como não utilizados?'
          );


        if (
          confirmar
        ) {

          resetarHistorico();

        }

      };


    footer.appendChild(
      resetButton
    );


    // ==========================================================
    // RENDERIZAR
    // ==========================================================

    function render(
      filter = ''
    ) {

      list.innerHTML =
        '';


      const pesquisa =
        normalize(
          filter
        )
          .toLowerCase();


      const usados =
        pegarUsados();


      const filtered =
        CONTACTS.filter(
          person => {

            // Esconde usados

            if (
              CONFIG.esconderUsados &&
              usados.includes(
                contatoId(
                  person
                )
              )
            ) {

              return false;

            }


            // Sem pesquisa

            if (
              !pesquisa
            ) {

              return true;

            }


            // Pesquisa

            return (
              person.fullName
                .toLowerCase()
                .includes(
                  pesquisa
                )
              ||
              person.email
                .toLowerCase()
                .includes(
                  pesquisa
                )
            );

          }
        );


      // ========================================================
      // CONTADOR
      // ========================================================

      const usadosDaLista =
        CONTACTS.filter(
          person =>
            usados.includes(
              contatoId(
                person
              )
            )
        )
          .length;


      const restantes =
        CONTACTS.length -
        usadosDaLista;


      info.textContent =
        restantes +
        ' restantes de ' +
        CONTACTS.length;


      // ========================================================
      // BASE VAZIA
      // ========================================================

      if (
        CONTACTS.length === 0
      ) {

        const aviso =
          document.createElement(
            'div'
          );


        aviso.style.cssText = `
          padding: 25px 15px;
          text-align: center;
          color: #777;
          font-size: 12px;
          line-height: 1.5;
        `;


        aviso.innerHTML = `
          <b>Nenhum contato carregado.</b>
          <br><br>
          Adicione os dados dentro do bloco
          <b>RAW</b> no início do script.
        `;


        list.appendChild(
          aviso
        );


        return;

      }


      // ========================================================
      // BOTÕES
      // ========================================================

      for (
        const person
        of filtered
      ) {

        const btn =
          document.createElement(
            'button'
          );


        btn.type =
          'button';


        btn.style.cssText = `
          display: block;
          width: 100%;
          box-sizing: border-box;
          text-align: left;
          padding: 10px;
          margin: 0 0 6px 0;
          border: 1px solid #e2e2e2;
          border-radius: 9px;
          background: #ffffff;
          cursor: pointer;
        `;


        // NOME

        const name =
          document.createElement(
            'div'
          );


        name.textContent =
          person.fullName;


        name.style.cssText = `
          font-size: 12px;
          font-weight: 700;
          color: #222222;
          white-space: nowrap;
          overflow: hidden;
          text-overflow: ellipsis;
        `;


        // EMAIL

        const email =
          document.createElement(
            'div'
          );


        email.textContent =
          person.email;


        email.style.cssText = `
          font-size: 10px;
          color: #777777;
          margin-top: 3px;
          white-space: nowrap;
          overflow: hidden;
          text-overflow: ellipsis;
        `;


        btn.append(
          name,
          email
        );


        // HOVER

        btn.onmouseenter =
          function () {

            btn.style.background =
              '#f5f5f5';

          };


        btn.onmouseleave =
          function () {

            btn.style.background =
              '#ffffff';

          };


        // CLIQUE

        btn.onclick =
          function () {

            const result =
              fillPerson(
                person
              );


            if (
              result.missing.length
            ) {

              status.style.color =
                '#9a6700';


              status.textContent =
                '⚠ ' +
                person.fullName +
                ' preenchido. Não encontrei: ' +
                result.missing.join(', ');

            }

            else {

              status.style.color =
                '#18794e';


              status.textContent =
                '✓ ' +
                person.fullName +
                ' preenchido. Revise e clique em Concluir Cadastro.';

            }

          };


        list.appendChild(
          btn
        );

      }


      // ========================================================
      // SEM RESULTADO
      // ========================================================

      if (
        filtered.length === 0
      ) {

        const vazio =
          document.createElement(
            'div'
          );


        vazio.style.cssText = `
          padding: 25px 15px;
          text-align: center;
          color: #777777;
          font-size: 12px;
        `;


        if (
          restantes <= 0
        ) {

          vazio.innerHTML = `
            <b>✓ Todos os contatos foram utilizados.</b>
            <br><br>
            Clique em "Restaurar todos"
            para começar novamente.
          `;

        }

        else {

          vazio.textContent =
            'Nenhum contato encontrado.';

        }


        list.appendChild(
          vazio
        );

      }

    }


    // ==========================================================
    // EVENTO DA BUSCA
    // ==========================================================

    search.addEventListener(
      'input',
      function () {

        render(
          search.value
        );

      }
    );


    // ==========================================================
    // FECHAR
    // ==========================================================

    const close =
      document.createElement(
        'button'
      );


    close.type =
      'button';


    close.textContent =
      '×';


    close.title =
      'Fechar';


    close.style.cssText = `
      position: absolute;
      top: 7px;
      right: 8px;
      width: 29px;
      height: 29px;
      border: 0;
      border-radius: 50%;
      background: transparent;
      cursor: pointer;
      font-size: 21px;
      color: #777777;
    `;


    close.onclick =
      function () {

        panel.remove();

      };


    panel.append(
      head,
      list,
      status,
      footer,
      close
    );


    document.body.appendChild(
      panel
    );


    render();

  }


  // ============================================================
  // MONITORAR BOTÃO DE CONCLUSÃO
  // ============================================================

  function monitorarBotaoCadastro() {

    // Evita listener duplicado

    if (
      window
        .__injectJSCadastroNeutroMonitorado
    ) {

      return;

    }


    window
      .__injectJSCadastroNeutroMonitorado =
      true;


    document.addEventListener(
      'click',
      function (event) {

        const botao =
          event.target.closest(
            `
              button,
              input[type="submit"],
              input[type="button"]
            `
          );


        if (
          !botao
        ) {

          return;

        }


        const texto =
          (
            botao.innerText ||
            botao.value ||
            botao.textContent ||
            ''
          )
            .trim()
            .toLowerCase();


        const ehConcluir =
          texto.includes(
            'concluir cadastro'
          )
          ||
          texto.includes(
            'finalizar cadastro'
          )
          ||
          texto ===
            'cadastrar'
          ||
          texto ===
            'concluir';


        if (
          !ehConcluir
        ) {

          return;

        }


        if (
          !CONTATO_ATUAL
        ) {

          return;

        }


        // ======================================================
        // MARCAR COMO UTILIZADO
        // ======================================================

        const contatoFinalizado =
          CONTATO_ATUAL;


        marcarComoUsado(
          contatoFinalizado
        );


        console.log(
          '[InjectJS] Contato marcado como usado:',
          contatoFinalizado.fullName
        );


        CONTATO_ATUAL =
          null;


        // ======================================================
        // ATUALIZAR PAINEL
        // ======================================================

        setTimeout(
          function () {

            if (
              document.getElementById(
                'injectjs-test-panel'
              )
            ) {

              createPanel();

            }

          },
          500
        );

      },
      true
    );

  }


  // ============================================================
  // INICIAR
  // ============================================================

  function iniciar() {

    createPanel();

    monitorarBotaoCadastro();

  }


  if (
    document.readyState ===
    'loading'
  ) {

    document.addEventListener(
      'DOMContentLoaded',
      iniciar,
      {
        once: true
      }
    );

  }

  else {

    iniciar();

  }

})();