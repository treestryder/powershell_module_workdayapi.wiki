Workday no longer supports SSL and TLS 1.0. As this WorkdayAPI module uses the Powershell Invoke-RestMethod, which uses the .Net WebRequest object, it is bound by .Net's default behavior. To force .Net to use the newer cryptography protocols, ensure you have the latest .Net update and set the following registry values.

    ### Set strong cryptography on 32 bit .Net Framework (version 4 and above)
    Set-ItemProperty -Path 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value '1' -Type DWord
    
    
    ### Set strong cryptography on 64 bit .Net Framework (version 4 and above)
    Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value '1' -Type DWord