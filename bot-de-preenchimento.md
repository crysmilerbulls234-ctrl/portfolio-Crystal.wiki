Welcome to the portfolio-Crystal wiki!
(function () {
  'use strict';

  // ============================================================
  // DADOS
  // Adicione as pessoas somente neste bloco.
  // ============================================================

  const PESSOAS = [

    /*
    {
      nome: "JOAO",
      sobrenome: "SILVA",
      email: "teste@exemplo.com",
      cpf: "00000000000",
      nascimento: "01/01/1990",
      celular: "21999999999"
    },

    {
      nome: "MARIA",
      sobrenome: "SOUZA",
      email: "teste2@exemplo.com",
      cpf: "00000000000",
      nascimento: "15/05/1985",
      celular: "21988888888"
    }
    */

  ];


  // ============================================================
  // CONFIGURAÇÕES
  // ============================================================

  const CONFIG = {
    marcarTermos: true,
    gerarSenhaAutomaticamente: true,

    posicaoPainel: {
      top: '70px',
      right: '20px'
    }
  };


  // ============================================================
  // GERADOR DE NÚMERO ALEATÓRIO
  // ============================================================

  function randomInt(min, max) {

    const array =
      new Uint32Array(1);

    crypto.getRandomValues(array);

    return (
      min +
      (
        array[0] %
        (max - min + 1)
      )
    );
  }


  // ============================================================
  // EMBARALHAR TEXTO
  // ============================================================

  function shuffle(texto) {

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
  // GERAR SENHA
  // ============================================================

  function gerarSenha() {

    const maiusculas =
      'ABCDEFGHJKLMNPQRSTUVWXYZ';

    const minusculas =
      'abcdefghijkmnopqrstuvwxyz';

    const numeros =
      '23456789';

    const especiais =
      '!@#$%&*?_-';

    const todos =
      maiusculas +
      minusculas +
      numeros +
      especiais;

    let senha = '';

    do {

      senha =
        maiusculas[
          randomInt(
            0,
            maiusculas.length - 1
          )
        ] +

        minusculas[
          randomInt(
            0,
            minusculas.length - 1
          )
        ] +

        numeros[
          randomInt(
            0,
            numeros.length - 1
          )
        ] +

        especiais[
          randomInt(
            0,
            especiais.length - 1
          )
        ];

      while (
        senha.length <
        14
      ) {

        senha +=
          todos[
            randomInt(
              0,
              todos.length - 1
            )
          ];
      }

      senha =
        shuffle(senha);

    }

    while (
      /abc|bcd|cde|def|qwe|wer|ert|123|234|345|456|567|678|789/i
        .test(senha)
    );

    return senha;
  }


  // ============================================================
  // LOCALIZAR INPUT
  // ============================================================

  function localizarCampo(palavras) {

    const inputs = [
      ...document.querySelectorAll(
        'input'
      )
    ];

    const termos =
      palavras.map(
        palavra =>
          palavra.toLowerCase()
      );


    // Procura por placeholder, name, id e autocomplete

    for (
      const input
      of inputs
    ) {

      const texto = [

        input.getAttribute(
          'placeholder'
        ),

        input.getAttribute(
          'name'
        ),

        input.getAttribute(
          'id'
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
            texto.includes(
              termo
            )
        )
      ) {

        return input;
      }
    }


    // Procura pelos labels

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
          .toLowerCase();


      const corresponde =
        termos.some(
          termo =>
            texto.includes(
              termo
            )
        );


      if (
        !corresponde
      ) {
        continue;
      }


      // Campo ligado pelo "for"

      if (
        label.htmlFor
      ) {

        const campo =
          document.getElementById(
            label.htmlFor
          );

        if (campo) {

          return campo;

        }

      }


      // Campo dentro do label

      const dentro =
        label.querySelector(
          'input'
        );

      if (dentro) {

        return dentro;

      }


      // Campo perto do label

      if (
        label.parentElement
      ) {

        const perto =
          label.parentElement
            .querySelector(
              'input'
            );

        if (perto) {

          return perto;

        }

      }

    }


    return null;
  }


  // ============================================================
  // PREENCHER INPUT CORRETAMENTE
  // Compatível com páginas React/Vue/etc.
  // ============================================================

  function preencherCampo(
    campo,
    valor
  ) {

    if (!campo) {

      return false;

    }


    if (
      valor === undefined ||
      valor === null
    ) {

      return false;

    }


    campo.focus();


    const prototype =
      Object.getPrototypeOf(
        campo
      );


    const descriptor =
      Object.getOwnPropertyDescriptor(
        prototype,
        'value'
      );


    if (
      descriptor &&
      descriptor.set
    ) {

      descriptor.set.call(
        campo,
        valor
      );

    }

    else {

      campo.value =
        valor;

    }


    campo.dispatchEvent(
      new Event(
        'input',
        {
          bubbles: true
        }
      )
    );


    campo.dispatchEvent(
      new Event(
        'change',
        {
          bubbles: true
        }
      )
    );


    campo.dispatchEvent(
      new Event(
        'keyup',
        {
          bubbles: true
        }
      )
    );


    campo.blur();


    return true;
  }


  // ============================================================
  // FORMATAR DATA
  // ============================================================

  function formatarData(
    campo,
    data
  ) {

    if (
      !campo ||
      !data
    ) {

      return data;

    }


    if (
      campo.type ===
      'date'
    ) {

      const formato =
        /^(\d{2})\/(\d{2})\/(\d{4})$/;


      const resultado =
        data.match(
          formato
        );


      if (
        resultado
      ) {

        return (
          resultado[3] +
          '-' +
          resultado[2] +
          '-' +
          resultado[1]
        );

      }

    }


    return data;
  }


  // ============================================================
  // MARCAR TERMOS
  // ============================================================

  function marcarTermos() {

    if (
      !CONFIG.marcarTermos
    ) {

      return;

    }


    const textos = [

      'termos de utilização',

      'política de privacidade'

    ];


    const labels = [
      ...document.querySelectorAll(
        'label'
      )
    ];


    textos.forEach(
      textoProcurado => {

        const label =
          labels.find(
            item =>

              (
                item.innerText ||
                item.textContent ||
                ''
              )

                .toLowerCase()

                .includes(
                  textoProcurado
                )

          );


        if (!label) {

          return;

        }


        let checkbox =
          null;


        if (
          label.htmlFor
        ) {

          checkbox =
            document.getElementById(
              label.htmlFor
            );

        }


        if (
          !checkbox
        ) {

          checkbox =
            label.querySelector(
              'input[type="checkbox"]'
            );

        }


        if (
          !checkbox &&
          label.parentElement
        ) {

          checkbox =
            label.parentElement
              .querySelector(
                'input[type="checkbox"]'
              );

        }


        if (
          checkbox &&
          !checkbox.checked
        ) {

          checkbox.click();

        }

      }
    );

  }


  // ============================================================
  // PREENCHER PESSOA
  // ============================================================

  function preencherPessoa(
    pessoa
  ) {

    const senha =
      CONFIG
        .gerarSenhaAutomaticamente
        ?
        gerarSenha()
        :
        pessoa.senha || '';


    const campos = {

      email:
        localizarCampo([
          'seu email',
          'email',
          'e-mail'
        ]),

      nome:
        localizarCampo([
          'nome'
        ]),

      sobrenome:
        localizarCampo([
          'sobrenome'
        ]),

      cpf:
        localizarCampo([
          'cpf'
        ]),

      nascimento:
        localizarCampo([
          'data de nascimento',
          'nascimento'
        ]),

      celular:
        localizarCampo([
          'celular',
          'telefone'
        ]),

      senha:
        localizarCampo([
          'sua senha',
          'senha'
        ]),

      repetirSenha:
        localizarCampo([
          'confirmar sua senha',
          'repetir senha'
        ])

    };


    // Evitar confundir Nome e Sobrenome

    if (
      campos.nome ===
      campos.sobrenome
    ) {

      const inputs = [
        ...document.querySelectorAll(
          'input'
        )
      ];


      campos.nome =
        inputs.find(
          input =>

            (
              input.placeholder ||
              ''
            )

              .trim()

              .toLowerCase() ===
            'nome'

        ) ||
        campos.nome;


      campos.sobrenome =
        inputs.find(
          input =>

            (
              input.placeholder ||
              ''
            )

              .trim()

              .toLowerCase() ===
            'sobrenome'

        ) ||
        campos.sobrenome;

    }


    preencherCampo(
      campos.email,
      pessoa.email || ''
    );


    preencherCampo(
      campos.nome,
      pessoa.nome || ''
    );


    preencherCampo(
      campos.sobrenome,
      pessoa.sobrenome || ''
    );


    preencherCampo(
      campos.cpf,
      pessoa.cpf || ''
    );


    preencherCampo(
      campos.nascimento,

      formatarData(
        campos.nascimento,
        pessoa.nascimento || ''
      )
    );


    preencherCampo(
      campos.celular,
      pessoa.celular || ''
    );


    preencherCampo(
      campos.senha,
      senha
    );


    preencherCampo(
      campos.repetirSenha,
      senha
    );


    marcarTermos();


    const camposNaoEncontrados =
      Object.entries(
        campos
      )

        .filter(
          ([nome, elemento]) =>
            !elemento
        )

        .map(
          ([nome]) =>
            nome
        );


    return {
      senha,
      camposNaoEncontrados
    };
  }


  // ============================================================
  // PAINEL
  // ============================================================

  function criarPainel() {

    const painelAntigo =
      document.getElementById(
        'injectjs-preenchimento'
      );


    if (
      painelAntigo
    ) {

      painelAntigo.remove();

    }


    const painel =
      document.createElement(
        'div'
      );


    painel.id =
      'injectjs-preenchimento';


    painel.style.cssText = `

      position: fixed;

      top:
        ${CONFIG.posicaoPainel.top};

      right:
        ${CONFIG.posicaoPainel.right};

      width: 330px;

      max-height: 82vh;

      background: white;

      border:
        1px solid #ddd;

      border-radius:
        14px;

      box-shadow:
        0 10px 35px rgba(0,0,0,.25);

      z-index:
        2147483647;

      font-family:
        Arial, sans-serif;

      overflow:
        hidden;

    `;


    // ============================================================
    // CABEÇALHO
    // ============================================================

    const cabecalho =
      document.createElement(
        'div'
      );


    cabecalho.style.cssText = `

      padding:
        12px;

      background:
        #f7f7f7;

      border-bottom:
        1px solid #ddd;

    `;


    const titulo =
      document.createElement(
        'div'
      );


    titulo.textContent =
      '⚡ Preenchimento rápido';


    titulo.style.cssText = `

      font-size:
        15px;

      font-weight:
        bold;

      margin-bottom:
        8px;

    `;


    const busca =
      document.createElement(
        'input'
      );


    busca.type =
      'text';


    busca.placeholder =
      'Buscar pessoa...';


    busca.style.cssText = `

      box-sizing:
        border-box;

      width:
        100%;

      padding:
        9px;

      border:
        1px solid #ccc;

      border-radius:
        8px;

    `;


    const contador =
      document.createElement(
        'div'
      );


    contador.textContent =
      PESSOAS.length +
      ' registros';


    contador.style.cssText = `

      font-size:
        11px;

      color:
        #777;

      margin-top:
        6px;

    `;


    cabecalho.append(
      titulo,
      busca,
      contador
    );


    // ============================================================
    // LISTA
    // ============================================================

    const lista =
      document.createElement(
        'div'
      );


    lista.style.cssText = `

      max-height:
        60vh;

      overflow-y:
        auto;

      padding:
        8px;

    `;


    // ============================================================
    // STATUS
    // ============================================================

    const status =
      document.createElement(
        'div'
      );


    status.textContent =
      'Escolha uma pessoa.';


    status.style.cssText = `

      padding:
        10px;

      border-top:
        1px solid #eee;

      font-size:
        12px;

      background:
        #fafafa;

    `;


    // ============================================================
    // MOSTRAR LISTA
    // ============================================================

    function renderizar(
      pesquisa = ''
    ) {

      lista.innerHTML =
        '';


      const termo =
        pesquisa
          .trim()
          .toLowerCase();


      const resultados =
        PESSOAS.filter(
          pessoa => {

            const texto = [

              pessoa.nome,

              pessoa.sobrenome,

              pessoa.email

            ]
              .join(' ')
              .toLowerCase();


            return (
              !termo ||
              texto.includes(
                termo
              )
            );

          }
        );


      resultados.forEach(
        pessoa => {

          const botao =
            document.createElement(
              'button'
            );


          botao.type =
            'button';


          botao.style.cssText = `

            display:
              block;

            width:
              100%;

            padding:
              10px;

            margin-bottom:
              6px;

            border:
              1px solid #ddd;

            border-radius:
              8px;

            background:
              white;

            cursor:
              pointer;

            text-align:
              left;

          `;


          const nomeCompleto =

            (
              (
                pessoa.nome ||
                ''
              ) +
              ' ' +
              (
                pessoa.sobrenome ||
                ''
              )
            )

              .trim();


          botao.innerHTML = `

            <div style="
              font-weight:bold;
              font-size:12px;
            ">

              ${nomeCompleto || 'Sem nome'}

            </div>

            <div style="
              font-size:10px;
              color:#777;
              margin-top:3px;
            ">

              ${pessoa.email || ''}

            </div>

          `;


          botao.onclick =
            function () {

              const resultado =
                preencherPessoa(
                  pessoa
                );


              if (
                resultado
                  .camposNaoEncontrados
                  .length
              ) {

                status.style.color =
                  '#9a6700';


                status.textContent =

                  'Preenchido. Campos não encontrados: ' +

                  resultado
                    .camposNaoEncontrados
                    .join(', ');

              }

              else {

                status.style.color =
                  '#18794e';


                status.textContent =

                  '✓ Cadastro preenchido. Revise antes de confirmar.';

              }

            };


          lista.appendChild(
            botao
          );

        }
      );


      if (
        resultados.length ===
        0
      ) {

        lista.innerHTML = `

          <div style="
            padding:20px;
            text-align:center;
            color:#888;
          ">

            Nenhum registro encontrado.

          </div>

        `;

      }

    }


    busca.addEventListener(
      'input',
      function () {

        renderizar(
          busca.value
        );

      }
    );


    // ============================================================
    // BOTÃO FECHAR
    // ============================================================

    const fechar =
      document.createElement(
        'button'
      );


    fechar.textContent =
      '×';


    fechar.style.cssText = `

      position:
        absolute;

      right:
        8px;

      top:
        5px;

      border:
        none;

      background:
        transparent;

      font-size:
        22px;

      cursor:
        pointer;

      color:
        #777;

    `;


    fechar.onclick =
      function () {

        painel.remove();

      };


    painel.append(
      cabecalho,
      lista,
      status,
      fechar
    );


    document.body.appendChild(
      painel
    );


    renderizar();

  }


  // ============================================================
  // INICIAR
  // ============================================================

  if (
    document.readyState ===
    'loading'
  ) {

    document.addEventListener(
      'DOMContentLoaded',
      criarPainel,
      {
        once: true
      }
    );

  }

  else {

    criarPainel();

  }

})();