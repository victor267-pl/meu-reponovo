# Samsung Galaxy Book4 — Hackintosh

Projeto de pesquisa e adaptação de uma configuração OpenCore para o **Samsung Galaxy Book4 NP750XGJ-KG4BR**.

> **Status: experimental / em desenvolvimento.** Esta documentação não representa uma EFI pronta. Ainda não há configuração testada neste notebook.

## Hardware de referência

| Componente | Modelo |
|---|---|
| Notebook | Samsung Galaxy Book4 NP750XGJ-KG4BR |
| Processador | Intel Core i5-1335U (13ª geração, Raptor Lake-U) |
| Gráficos integrados | Intel Iris Xe (80 EUs) |
| Memória | 8 GB LPDDR4x |
| Armazenamento | SSD NVMe de 256 GB |
| Wi-Fi / Bluetooth | Intel Wi-Fi 6 AX201 |

## Objetivo

Investigar a viabilidade de executar o macOS neste equipamento usando OpenCore, documentando:

- configuração de boot e estrutura da EFI;
- identificação e mapeamento de ACPI;
- controladores I2C, touchpad e teclado;
- áudio, USB e gerenciamento de energia;
- compatibilidade de Wi-Fi e Bluetooth;
- limitações da GPU Intel Iris Xe no macOS.

## Referência inicial

Uma configuração de outro notebook com o mesmo processador pode servir apenas como **referência de estudo**. ACPI, mapeamento USB, áudio, SMBIOS, dispositivos internos e demais ajustes precisam ser verificados e adaptados ao Galaxy Book4.

Nenhuma EFI de outro modelo deve ser instalada diretamente neste notebook sem auditoria e adaptação.

## Segurança

- Faça backup dos dados antes de qualquer alteração nas partições ou no firmware.
- Preserve a possibilidade de iniciar o Windows.
- Não use número de série, MLB, UUID ou ROM de outra pessoa. Gere valores próprios ao configurar o SMBIOS.
- Não publique dumps ACPI, números de série ou identificadores pessoais sem revisar o conteúdo.
- Não considere aceleração gráfica, suspensão, bateria, áudio ou rede funcionais até que sejam testados neste modelo.

## Próximas etapas

1. Revisar o relatório completo do Hardware Sniffer.
2. Confirmar os IDs PCI e os dispositivos ACPI do equipamento.
3. Avaliar a compatibilidade real da GPU e das versões de macOS pretendidas.
4. Preparar uma EFI específica, com configuração mínima e documentada.
5. Testar inicialização por USB sem modificar a instalação do Windows.
6. Registrar resultados, erros conhecidos e componentes não suportados.

## Aviso

Hackintosh é um projeto não oficial. Compatibilidade não é garantida e atualizações do macOS podem causar falhas. Este repositório é destinado a estudo e documentação; não distribui uma EFI validada para o Samsung Galaxy Book4 neste momento.
