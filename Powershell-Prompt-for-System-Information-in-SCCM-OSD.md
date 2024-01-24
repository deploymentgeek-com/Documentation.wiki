## Add TS Variable to disable prompt for Refresh scenarios
- Add a ```Set Task Sequence Variable``` step and name it ```Disable SystemInfo Prompt```
- This step goes in the Online area prior to rebooting into WinPE
- Task Sequence Variable: SystemInfoPrompt
- Value: Disabled

## Create System Prompt Package

- Obtain ServiceUI.exe from the following MDT folder:
  ```C:\Program Files\Microsoft Deployment Toolkit\Templates\Distribution\Tools\x64```
- Copy ServiceUI.exe to a source location folder for the new package

## Add Powershell Script

```Prompt-SystemInfo.ps1```

```Powershell
# System.Windows.Forms Assembly
[void][System.Reflection.Assembly]::LoadWithPartialName("System.Windows.Forms")

# TS Init
$TSEnv = New-Object -COMObject Microsoft.SMS.TSEnvironment

# Create Form
$form = New-Object System.Windows.Forms.Form
$form.Text = "System Information"
$form.Size = New-Object System.Drawing.Size(300,230)
$form.StartPosition = "CenterScreen"

# Computername Label
$label1 = New-Object System.Windows.Forms.Label
$label1.Text = "ComputerName:"
$label1.Location = New-Object System.Drawing.Point(10,10)
$label1.AutoSize = $true
$form.Controls.Add($label1)

# Computername Textbox
$cndefault = $TSEnv.Value("OSDComputerName")
$textbox1 = New-Object System.Windows.Forms.TextBox
$textbox1.Location = New-Object System.Drawing.Point(10,40)
$textbox1.Size = New-Object System.Drawing.Size(260,20)
$textbox1.Text = "$cndefault"
$form.Controls.Add($textbox1)

# Domain Label
$label2 = New-Object System.Windows.Forms.Label
$label2.Text = "Domain:"
$label2.Location = New-Object System.Drawing.Point(10,70)
$label2.AutoSize = $true
$form.Controls.Add($label2)

# Domain Dropdown
$dropdown = New-Object System.Windows.Forms.ComboBox
$dropdown.Location = New-Object System.Drawing.Point(10,100)
$dropdown.Size = New-Object System.Drawing.Size(260,20)
$dropdown.DropDownStyle = [System.Windows.Forms.ComboBoxStyle]::DropDownList
$dropdown.Items.Add("domain1.tld")
$dropdown.Items.Add("domain2.tld")
$dropdown.Items.Add("domain3.tld")
$dropdown.Items.Add("domain4.tld")
$dropdown.SelectedIndex = 0
$form.Controls.Add($dropdown)

# OK Button
$button = New-Object System.Windows.Forms.Button
$button.Text = "OK"
$button.Location = New-Object System.Drawing.Point(100,140)
$button.Size = New-Object System.Drawing.Size(75,23)
$button.DialogResult = [System.Windows.Forms.DialogResult]::OK
$form.AcceptButton = $button
$form.Controls.Add($button)

# Show Form
$result = $form.ShowDialog()

# Populate Variables on Submission
if ($result -eq [System.Windows.Forms.DialogResult]::OK) {
    $Computername = $textbox1.Text
    $Domain = $dropdown.SelectedItem
    $TSEnv.Value("OSDComputerName") = $Computername
    $TSEnv.Value("OSDDomainName") = $Domain
    Write-Host "OSDComputerName set to: " + $TSEnv.Value("OSDComputerName")
    Write-Host "DomainName set to: " + $TSEnv.Value("OSDDomainName")
}

```
### You should now have a package with the ```ServiceUI.exe``` and ```Prompt-SystemInfo.ps1``` files
## Distribute this package to DPs
## Create ```Prompt for System Information``` Task
- New ```Run Command Line``` task named ```Prompt for System Information```
- This step gets placed after the ```Restart in Windows PE``` task
- It's command line:
```cmd
ServiceUI.exe -process:TSProgressUI.exe %SYSTEMROOT%\System32\WindowsPowerShell\v1.0\powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File Prompt-SystemInfo.ps1
```
- Check ```Package``` and select the ```Prompt for System Information``` package
- In the Options tab, add a ```Task Sequence``` condition:
  - Variable: SystemInfoPrompt
  - Condition: not equals
  - Value: Disabled



