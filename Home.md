cls
$liste = @('D','E','F','I','J','K','L','M')

## ENTRE NB CARD ##
$NBcard = 4
###################

$NBcard = $NBcard +1

for (($i = 1); $i -lt $NBcard; $i++)
{
    clear-disk -Confirm:$false -number $i -removedata 
}

Write-Host('CLEAN OK')


for (($i = 1); $i -lt $NBcard; $i++)
{
    new-partition -disknumber $i -usemaximumsize -DriveLetter $liste[$i] | format-volume -filesystem FAT32 -newfilesystemlabel BOS
    $test = $liste[$i] + ':\'
    Copy-Item "C:\Users\Firstblock\Desktop\BRAIIN TEST\*" "$test"
}
Write-Host('TERMINER')

