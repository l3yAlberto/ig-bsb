<template>
  <div class="container-fluid pt-4 position-relative">
    <IconList data-bs-toggle="offcanvas" href="#offcanvasExample" role="button" aria-controls="offcanvasExample"
      class="position-absolute d-lg-none bg-laranja rounded text-light top-0 end-0 me-5 mt-2" width="2rem"
      height="2rem" />

    <div class="offcanvas offcanvas-end" tabindex="-1" id="offcanvasExample" aria-labelledby="offcanvasExampleLabel">

      <div class="offcanvas-header">
        <h5 class="offcanvas-title" id="offcanvasExampleLabel">
          <img src="@/assets/IG_BSB_H.svg">
        </h5>
        <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Close"></button>
      </div>

      <div class="offcanvas-body">
        <div class="accordion" id="accordionPanelsStayOpenExample">
          <div class="accordion-item">
            <h2 class="accordion-header">
              <button class="accordion-button" type="button" data-bs-toggle="collapse"
                data-bs-target="#panelsStayOpen-collapseOne" aria-expanded="true"
                aria-controls="panelsStayOpen-collapseOne">
                Quer fazer um pedido de oração?
              </button>
            </h2>
            <div id="panelsStayOpen-collapseOne" class="accordion-collapse collapse show">
              <div class="accordion-body">
                <div class="d-flex align-items-center">
                  <img src="@/assets/QR_CODE_RD.webp" alt="QR Code" class="rounded" width="125rem" height="125rem">
                  <div class="ms-3">
                    <div>Clique <a href="https://wa.me/556191332389" class="link-offset-2" target="_blank">AQUI</a>
                      ou acesse pelo QRCode ao lado e faça</div>
                    <div>uma breve descrição sobre sua necessidade de oração.</div>
                    <div>Se desejar, entraremos em contato para mais um suporte espiritual mais particularizado</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="accordion-item">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
                data-bs-target="#panelsStayOpen-collapseTwo" aria-expanded="false"
                aria-controls="panelsStayOpen-collapseTwo">
                Você quer ser um missionário?
              </button>
            </h2>
            <div id="panelsStayOpen-collapseTwo" class="accordion-collapse collapse">
              <div class="accordion-body">
                <div class="d-flex align-items-center">
                  <img src="@/assets/QR_CODE_CEAPE.webp" alt="QR Code" class="rounded" width="125rem" height="125rem">
                  <div class="ms-3">
                    Clique <a href="https://wa.me/556198181449" class="link-offset-2" target="_blank">AQUI</a>
                    ou acesse pelo QRCode ao lado e compartilhe conosco se Deus tem colocado em seu coração o
                    desejo de ser missionário. Caso deseje, entraremos em contato para caminhar com você e oferecer um
                    suporte mais próximo nesse
                    chamado.
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="accordion-item">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
                data-bs-target="#panelsStayOpen-collapseThree" aria-expanded="false"
                aria-controls="panelsStayOpen-collapseThree">
                Cremos que
              </button>
            </h2>
            <div id="panelsStayOpen-collapseThree" class="accordion-collapse collapse">
              <div class="accordion-body">
                <div class="p-2">
                  Reunimo-nos sob o princípio de 1 Coríntios 1:2. Onde todos os santos daquele lugar, ou seja, aqueles
                  que
                  creram no nome de Jesus constituem a igreja naquela cidade.
                </div>
              </div>
            </div>
          </div>
          <div class="accordion-item">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
                data-bs-target="#panelsStayOpen-collapseFuor" aria-expanded="false"
                aria-controls="panelsStayOpen-collapseFuor">
                Conheça também
              </button>
            </h2>
            <div id="panelsStayOpen-collapseFuor" class="accordion-collapse collapse">
              <div class="accordion-body">
                <div class="p-2">
                  Conheça também
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>


    <div class="d-flex justify-content-center mb-4 mt-2">
      <img src="@/assets/IG_BSB_H.svg">
    </div>

    <div class="row d-none d-lg-flex justify-content-center">
      <div class="col-10 bg-laranja position-relative nav-navigation d-flex justify-content-around p-2">

        <div class="site-navigation">
          <div class="user-select-none" style="cursor: pointer;">Quer fazer um pedido de oração?</div>
          <div class="sub bg-laranja rounded-bottom">
            <div class="d-flex align-items-center">
              <img src="@/assets/QR_CODE_RD.webp" alt="QR Code" class="rounded" width="125rem" height="125rem">
              <div class="ms-3">
                <div>Clique <a href="https://wa.me/556191332389" class="link-light link-offset-2"
                    target="_blank">AQUI</a>
                  ou acesse pelo QRCode ao lado e faça</div>
                <div>uma breve descrição sobre sua necessidade de oração.</div>
                <div>Se desejar, entraremos em contato para mais um suporte espiritual mais particularizado</div>
              </div>
            </div>
          </div>
        </div>

        <div class="site-navigation">
          <div class="user-select-none" style="cursor: pointer;">Você quer ser um missionário?</div>
          <div class="sub bg-laranja rounded-bottom">
            <div class="d-flex align-items-center">
              <img src="@/assets/QR_CODE_CEAPE.webp" alt="QR Code" class="rounded" width="125rem" height="125rem">
              <div class="ms-3">
                Clique <a href="https://wa.me/556198181449" class="link-light link-offset-2" target="_blank">AQUI</a>
                ou acesse pelo QRCode ao lado e compartilhe conosco se Deus tem colocado em seu coração o
                desejo de ser missionário. Caso deseje, entraremos em contato para caminhar com você e oferecer um
                suporte mais próximo nesse
                chamado.
              </div>
            </div>
          </div>
        </div>

        <div class="site-navigation">
          <div class="user-select-none" style="cursor: pointer;">Cremos que</div>
          <div class="sub bg-laranja rounded-bottom">
            <div class="p-3">
              Reunimo-nos sob o princípio de 1 Coríntios 1:2. Onde todos os santos daquele lugar, ou seja, aqueles que
              creram no nome de Jesus constituem a igreja naquela cidade.
            </div>
          </div>
        </div>

        <div class="site-navigation">
          <div class="user-select-none" style="cursor: pointer;">Conheça também</div>
          <div class="sub bg-laranja rounded-bottom">
            <div class="p-2">
              Conheça também
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="row justify-content-center mt-4">
      <div class="col-11 col-lg-10">
        <div class="d-lg-flex">
          <Banner :src="IG_BSB_PAO" titulo="REUNIÕES" class="width-img-lg me-lg-2"
            conteudo="Acontecem todos os finais de semana, com início às 19h30 aos sábados e às 9h30 aos domingos." />
          <div class="width-img-md ms-lg-1">
            <Banner :src="IG_BSB_REUNIÃO" titulo="AGENDA ESPECIAL"
              conteudo="A Conferência da Região 1 acontecerá no Local de Reuniões de Brasília, nos dias 25 e 26 de outubro" />
            <Banner :src="IG_BSB_CEAPE" titulo="CEAPE EM CAMPO"
              conteudo="Centro de Aperfeiçoamento para Propagação do Evangelho" />
          </div>
        </div>
      </div>
    </div>

    <div class="row justify-content-center">
      <div class="col-11 col-lg-10">
        <div class="d-lg-flex justify-content-between">
          <!-- justify-content-around -->
          <Banner :src="IG_BSB_IMERSAO" titulo="IMERSÃO DIÁRIA" class="width-img-md me-lg-1"
            conteudo="Receba a direção da palavra profética do dia" />
          <Banner :src="IG_BSB_ADOLA" titulo="CASA DE ADOLESCENTES" class="width-img-md mx-lg-2"
            conteudo="Jovens consagrados ao Senhor" />
          <Banner :src="IG_BSB_LEITURA" titulo="RODA DE LEITURA" class="width-img-md ms-lg-1"
            conteudo="Participe da leitura de livros que conduzem a Vida" />
        </div>
      </div>
    </div>
    <div class="row justify-content-center mt-4">
      <div class="col-11 col-lg-10 p-3 rounded-5" style="background-color: #082d50 !important;">
        <a href="https://www.institutovidaparatodos.org.br"
          class="link-underline link-underline-opacity-0 align-items-center d-lg-flex justify-content-evenly bold fs-5"
          target="_blank" rel="noopener noreferrer">
          <img class="d-block m-auto m-lg-0" src="@/assets/ivpt.webp" alt="...">
          <span class="d-block text-center mt-1 mt-lg-0" style="color: #66dae8;">Saiba mais sobre a obra do Senhor em
            toda a Terra</span>
        </a>
      </div>
    </div>
    <div class="row justify-content-center mt-4 py-3" style="background-color: #324e9c;">
      <div class="col-11 col-lg-10">
        <div class="d-block m-auto d-lg-flex justify-content-evenly w-100 text-light">
          <div class="w-lg-50 d-flex align-items-center">
            <img src="@/assets/QR_CODE_PIX.webp" class="rounded ms-lg-5 box" width="125rem" height="125rem">
            <div class="align-content-center ms-4">
              <div class="bold fs-5">Ofertas:</div>
              <div class="fs-oferta"><span class="bold">Instituição:</span> 403 - Banco Cora SCFI</div>
              <div class="fs-oferta"><span class="bold">Agência:</span> 0001 <span class="bold">Conta:</span> 2576975-5
              </div>
              <div class="fs-oferta"><span class="bold">Chave PIX:</span> ofertas.igrejaembsb@gmail.com</div>
            </div>
          </div>

          <div class="d-none d-lg-flex container-linha mx-5">
            <div class="linha-vertical"></div>
          </div>

          <div class="w-lg-50 mt-4 mt-lg-0 d-flex align-items-center">
            <img src="@/assets/IG_BSB_PB_V.svg" width="150rem">
            <div class="ps-3 ps-lg-5 lh-sm">
              <div>
                SGAS 607 Conj. C, Mód. 48, AV L2 sul
                Asa sul - Brasília - DF / Cep: 70200-670
              </div>
              <div>Fone 3242-4564 / 98412-7970</div>
              <div class="py-1">Contatos disponíveis de segunda a sexta de 08 às 18h</div>
              <div class="d-flex justify-content-center align-items-center">
                <div class="bg-light d-inline-flex rd-color rounded-4 p-1 px-2">
                  <a href="https://www.youtube.com/@IgrejaemBrasilia1" target="_blank"
                    class="text-decoration-none align-content-center me-3">
                    <IconYoutube width="2rem" height="2rem" />
                  </a>
                  <a href="https://www.youtube.com/@IgrejaemBrasilia1" target="_blank"
                    class="text-decoration-none align-content-center">
                    <IconInstagram width="1.5rem" height="1.5rem" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Banner from '@/components/Banner.vue';
import IconInstagram from '@/components/icons/iconInstagram.vue';
import IconList from '@/components/icons/iconList.vue';
import IconYoutube from '@/components/icons/iconYoutube.vue';
import IG_BSB_REUNIÃO from "@/assets/IG_BSB_REUNIÃO.webp";
import IG_BSB_ADOLA from "@/assets/IG_BSB_ADOLA.webp";
import IG_BSB_JOVEM from "@/assets/IG_BSB_JOVEM.webp";
import IG_BSB_PAO from "@/assets/IG_BSB_PAO.webp";
import IG_BSB_IMERSAO from "@/assets/IG_BSB_IMERSAO.webp";
import IG_BSB_LEITURA from "@/assets/IG_BSB_LEITURA.webp";
import IG_BSB_CEAPE from "@/assets/IG_BSB_CEAPE.webp";
</script>

<style>
.line {
  width: 1px;
  height: 75%;
  background: #ccc;
}

.img {
  object-fit: cover;
}

.site-navigation>.sub {
  position: absolute;
  z-index: 2;
  top: 100%;
  left: 0;
  overflow: hidden;
  width: 100%;
  max-height: 0;
  box-sizing: border-box;
  transition: max-height .3s ease-in-out 0ms;
}

.site-navigation:hover {
  color: rgba(0, 0, 0, 0.4);
  border-bottom: var(--bs-border-width) var(--bs-border-style) var(--bs-border-color);
}

.site-navigation:hover>.sub {
  max-height: 1500px;
  box-shadow: 0 2px 6px 0 rgba(0, 0, 0, .1);
  transition: max-height 1s ease-in-out .2s;
}

.nav-navigation:has(.site-navigation:hover) {
  border-bottom-left-radius: 0 !important;
  border-bottom-right-radius: 0 !important;
}

nav-navigation::before {
  content: "";
  position: absolute;
  inset: 0;
  box-shadow: inset 6px 6px 12px rgba(0, 0, 0, .3);
  pointer-events: none;
}

.nav-navigation {
  border-radius: var(--bs-border-radius);
  /* border-top-left-radius: var(--bs-border-radius);
  border-top-right-radius: var(--bs-border-radius);
  border-bottom-left-radius: var(--bs-border-radius);
  border-bottom-right-radius: var(--bs-border-radius); */
  font-weight: bold;
  color: #ffffff;
}

.bg-laranja {
  background-color: #f19c09;
}

.sub>div {
  color: #ffffff;
  padding: 1.5rem;
}

.rd-color {
  color: #324e9c !important;
}

.box {
  border: .3rem solid #1d3e87;
  box-shadow: 0 0 0 .1rem #fff7ba;
}

.container-linha {
  display: flex;
  align-items: center;
  /* centraliza vertical */
}

.linha-vertical {
  width: 1px;
  height: 80%;
  background: #ccc;
}

.fs-oferta {
  font-size: .8rem;
}

@media (min-width: 992px) {
  .lg {
    width: 32%;
  }

  .width-img-md {
    width: 33.33%;
  }

  .width-img-lg {
    width: 66.66%;
  }
}
</style>