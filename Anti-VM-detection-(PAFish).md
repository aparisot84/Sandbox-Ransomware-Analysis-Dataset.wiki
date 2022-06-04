Esta seção é destinada a explicar as manobras feitas na máquina virtual para que os ransomware detectassem estarem rodando em uma VM

Após a execução do PaFish, os seguintes itens foram sinalizados para correção: 


\begin{itemize}
  \item{Informações baseadas na CPU:}
    \begin{itemize}
      \item Hypervisor bit in CPUID
      \item Difference between CPU timestamp counters
      \item Known VM vendors for CPUID hypervisor
    \end{itemize}
  \item{Registro:}
    \begin{itemize}
      \item SystemBiosVersion
      \item VideoBiosVersion
      \item SystemBiosDate
      \item HKLM$\backslash$$\backslash$HARDWARE$\backslash$$\backslash$ACPI$\backslash$$\backslash$DSDT$\backslash$$\backslash$VBOX\_\_
      \item HKLM$\backslash$$\backslash$HARDWARE$\backslash$$\backslash$ACPI$\backslash$$\backslash$FADT$\backslash$$\backslash$VBOX\_\_
      \item HKLM$\backslash$$\backslash$HARDWARE$\backslash$$\backslash$ACPI$\backslash$$\backslash$RSDT$\backslash$$\backslash$VBOX\_\_
    \end{itemize}
  \item{Outros:}
   \begin{itemize}
     \item{Vbox Devices using VMI}
     \item{Mac address starting with 08:00:27}
   \end{itemize}
\end{itemize}

Para correção dos indicadores de virtualização listados pelo PaFish, as entradas no Registro do Windows foram alteradas para os mesmos valores da máquina hospedeira e o MAC \textit{adress} foi substituído nas configurações do VirtualBox. Os indicadores relativos às informações da CPU foram mantidas pois teríamos que fazer um \textit{patch} no \textit{hypervisor} (VirtualBox) ou \textit{hooking} nas funções de chamada de informações do CPUID.

Adicionalmente, foram instalados alguns programas para .......Instalação de alguns programas como Mozilla Thunderbird, Mozilla Firefox, MS Ofice 2016, Winrar, VLC Media Player e Java, além disso, foram gravados arquivos em pastas de trabalho do Windows, na lixeira e no Desktop.

Como alguns malware verificam histórico de utilização do Sistema Operacional, a instalação dos programas trouxe outro beneficio: historico de navegação e instalação........

Adicionalmente, foram distribuídos pelas principais pastas de documentos do Windows arquivos de vários formatos para servirem como isca (como pdf, docx, doc, txt, ppt e pptx)

Não foi instalado os adicionais de convidados do VirtualBox, para evitar assinaturas de virtualização.
