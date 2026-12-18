# 제출용 3개 파일 (최종)

제출물은 다음 3종입니다.

1. `2457023_KoEunji(최종).pdf`
2. `2457023_KoEunji(최종).ipynb.part00` ~ `part05`
3. `2457023_KoEunji(최종).zip.part00` ~ `part05`

IPYNB와 ZIP은 GitHub 대용량 제한을 피하기 위해 분할했습니다. 같은 폴더에 모든 part 파일을 내려받은 뒤 아래 명령으로 복원하세요.

Windows PowerShell:

```powershell
$out = [System.IO.File]::Create("2457023_KoEunji(최종).ipynb")
Get-ChildItem ".\2457023_KoEunji(최종).ipynb.part*" | Sort-Object Name | ForEach-Object { $in=[System.IO.File]::OpenRead($_.FullName); $in.CopyTo($out); $in.Dispose() }
$out.Dispose()

$out = [System.IO.File]::Create("2457023_KoEunji(최종).zip")
Get-ChildItem ".\2457023_KoEunji(최종).zip.part*" | Sort-Object Name | ForEach-Object { $in=[System.IO.File]::OpenRead($_.FullName); $in.CopyTo($out); $in.Dispose() }
$out.Dispose()
```

macOS/Linux:

```bash
cat '2457023_KoEunji(최종).ipynb.part'* > '2457023_KoEunji(최종).ipynb'
cat '2457023_KoEunji(최종).zip.part'* > '2457023_KoEunji(최종).zip'
```

