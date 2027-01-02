<img width="3200" height="1000" alt="41b9e475-a39b-4c7e-b34a-feeaf394fd31" src="https://github.com/user-attachments/assets/2550d5d5-b254-48d0-915b-5fb63a0c2802" />


<p align="center">
  <a href="https://github.com/DGO2022/puma-en-tu-cmd">
    <img src="https://raw.githubusercontent.com/DGO2022/puma-en-tu-cmd/main/vista-previa.gif" width="100%" alt="Un puma corre por los Andes al atardecer y caen las letras DEGO" />
  </a>
</p>

**Este puma corre dentro de tu terminal.** Maximiza la ventana, pega el comando de la tuya y dale Enter. Para salir, presiona Ctrl + C.

**CMD** (Símbolo del sistema)

```
powershell -c "$p = (irm https://raw.githubusercontent.com/DGO2022/puma-en-tu-cmd/main/animacion.txt) -split '\n'; while ($p) { $p | foreach { [Console]::Write($_); Start-Sleep -m 50 } }"
```

**PowerShell**

```
$p = (irm https://raw.githubusercontent.com/DGO2022/puma-en-tu-cmd/main/animacion.txt) -split '\n'; while ($p) { $p | foreach { [Console]::Write($_); Start-Sleep -m 50 } }
```

**Git Bash, Linux, WSL o Mac**

```
p=$(curl -s --compressed https://raw.githubusercontent.com/DGO2022/puma-en-tu-cmd/main/animacion.txt); while [ "$p" ]; do while IFS= read -r f; do printf %s "$f"; sleep .05; done <<< "$p"; done
```
