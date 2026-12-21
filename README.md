# Liquid Glass Lab

Aplicativo iOS nativo em SwiftUI para explorar controles, materiais, fundos e animações. Este repositório contém projeto Xcode compartilhado, scheme e workflow de CI para produzir um pacote IPA como artifact.

## Identificadores e configuração

- **Bundle ID:** `dev.liquidglasslab.app`
- **Scheme:** `LiquidGlassLab` (compartilhado em `LiquidGlassLab.xcodeproj/xcshareddata/xcschemes/LiquidGlassLab.xcscheme`)
- **Deployment target:** iOS 17.0
- **Target device family:** iPhone e iPad (`TARGETED_DEVICE_FAMILY = 1,2`)
- **Workflow CI:** Xcode 16.4 em `macos-15`; informa o SDK instalado no log do job e compila para `iphoneos`.
- **Assets:** não há assets externos nem catálogo de imagens. Os fundos ilustrativos são desenhados localmente em SwiftUI.

## Gerar IPA no GitHub Actions

1. Coloque esta pasta/repositório no GitHub, preservando `.github/workflows/build-ipa.yml` e o scheme compartilhado. O workflow dispara em push para `main`/`master` quando os arquivos do app/workflow mudarem, ou manualmente.
2. Para execução manual: abra **Actions → Build Liquid Glass Lab IPA → Run workflow** e selecione a branch.
3. Aguarde o job terminar. O workflow foi configurado, mas **não foi executado por esta entrega**; não há build aprovado ou artifact já publicado.
4. Na página daquela execução, baixe o artifact **LiquidGlassLab-unsigned-ipa**. O artifact contém `LiquidGlassLab-unsigned.ipa` e expira em 14 dias.
5. Abra os logs `Report toolchain` para ver as versões efetivas do Xcode e SDK usadas pelo runner daquela execução.

O workflow compila Release para dispositivo com `CODE_SIGNING_ALLOWED=NO` e empacota o `.app` em `Payload/` dentro do IPA. Isso permite verificar o build e transportar o pacote, mas **não assina o app**. Não o descreva como IPA assinado ou pronto para instalar. Em geral, instalação em dispositivo iOS requer assinatura/provisionamento aceitos pelo sistema/instalador. O iDroid documenta aceitação de IPA não criptografado, mas isso não significa que todo IPA sem assinatura seja instalável. Para instalação, use um método suportado pelo seu ambiente para assinar a app (certificado e provisioning profile adequados) e verifique a documentação da versão de iDroid/iOS em uso. IPA criptografado de App Store não é equivalente a uma build de desenvolvimento e o README do iDroid declara que não executa esses pacotes.

### Compilar localmente em macOS

Requer Xcode com SDK iOS. Veja o que está realmente instalado:

```sh
xcodebuild -version
xcodebuild -showsdks
xcrun --sdk iphoneos --show-sdk-version
```

Build de dispositivo sem assinatura (serve para validar compilação, não para instalação direta):

```sh
xcodebuild -project LiquidGlassLab.xcodeproj \
  -scheme LiquidGlassLab -configuration Release \
  -sdk iphoneos -destination 'generic/platform=iOS' \
  -derivedDataPath build/DerivedData \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO build
```

O produto fica em `build/DerivedData/Build/Products/Release-iphoneos/LiquidGlassLab.app`. Para criar o mesmo pacote de transporte do workflow:

```sh
mkdir -p build/ipa/Payload
 ditto build/DerivedData/Build/Products/Release-iphoneos/LiquidGlassLab.app build/ipa/Payload/LiquidGlassLab.app
(cd build/ipa && zip -qry ../../LiquidGlassLab-unsigned.ipa Payload)
```

Para instalação em dispositivo, configure em Xcode assinatura e provisioning profile válidos (ou seu processo de distribuição apropriado) e exporte uma build assinada. Não coloque certificados, perfis ou segredos no repositório público. O workflow fornecido intencionalmente não usa secrets nem tenta assinar.

## iDroid: referência, instalação e versão

O repositório `tiann/iDroid` consultado para esta implementação informa no README que o firmware indicado é **iOS 27.2.1 para iPhone 14**, descreve instalação de IPA não criptografado por compartilhamento/ação “Install in iOS”, e alerta que apps de App Store criptografados não funcionam. Isso é informação publicada pelo README, não medição da versão ativa de um aparelho nem prova de compatibilidade deste app com essa build.

O ambiente original desta tarefa era Linux x86_64, sem `xcodebuild`, Swift ou dispositivo iDroid conectado. Portanto não foi possível confirmar versão de iOS/SDK/iDroid em execução, compilar, instalar ou testar. **Nenhum resultado de build/teste é alegado.** A execução do workflow no GitHub também precisa ser iniciada pelo usuário; este ambiente não tem acesso ao repositório GitHub do usuário para dispará-la.

Para testar após obter uma build assinada aceita pelo seu ambiente:

1. Complete o setup do iDroid no Android e confira requisitos de hardware/firmware na documentação da versão instalada. O README de iDroid lista arm64 com LSE, GPU suportada, Android 11+, 6 GB RAM (8 GB recomendado) e 50 GB livres.
2. Inicie iOS. Compartilhe/abra a build IPA pelo método **Install in iOS** descrito pelo próprio iDroid, seguindo requisitos de assinatura da versão que instalou.
3. Na tela inicial, abra Liquid Glass Lab e percorra os separadores Galeria, Visual e Movimento; interaja com botões, toggle, segmentos, slider, menu, popover, alerta, folha, fundos, arraste, mola e transformação.
4. Verifique VoiceOver e Reduce Motion em Ajustes de Acessibilidade. Haptics não estão incluídas, pois não foram validadas nesse ambiente.
5. Registre modelo do Android/GPU, versão do iDroid (About), versão do iOS reportada no dispositivo, Xcode e SDK do build, e método de assinatura para que o resultado seja reproduzível.

Documentos de referência: https://github.com/tiann/iDroid (README.md, KNOWN-ISSUES.md, docs/building.md, docs/development.md). As instruções e limitações podem mudar entre revisões.

## Funcionalidades implementadas

- Galeria: botão de ação, botões com ícone, estado pressionado/desativado, Toggle, seletor segmentado, Slider, Menu, cartão expansível, ações tipo toolbar, popover, alerta e folha modal.
- Laboratório visual: ambientes com gradientes/cor, fundo animado abstrato, materiais SwiftUI e simulação ajustável de vidro; alternância claro/escuro.
- Movimento: toque/arraste, mola com parâmetros de resposta/amortecimento, transformação de forma, parallax por arraste e reinício.
- Feedback visual para ações, rótulos de acessibilidade em controles relevantes e respeito a Reduce Motion na animação configurável.

## APIs nativas versus simulações e limites

**Nativo SwiftUI/iOS:** `Material` (`ultraThin`, `thin`, `regular`, `thick`), `Button`, `Toggle`, `Picker` segmentado, `Slider`, `Menu`, `.popover`, `.alert`, `.sheet`, controles de navegação, gestos e `Animation.spring`. O sistema controla a aparência dos materiais; resultados dependem da versão do iOS e das preferências de acessibilidade.

**Simulado/customizado:** placa de “vidro customizado” (opacidade/contorno), fundos abstratos animados/desenhados, aviso toast, transformação de forma e parallax obtido por arraste. Esses exemplos demonstram composições e animação SwiftUI, não reproduzem integralmente a implementação ou física do Liquid Glass do sistema.

Não são usadas APIs privadas nem há chamada a uma API pública específica chamada `glassEffect`. Não há fotografia/importação de imagens, vibração tátil ou ajuste de propriedades internas do material nativo. O código foi escrito neste ambiente sem toolchain Apple e ainda requer compilação e validação real no Xcode/iDroid.
