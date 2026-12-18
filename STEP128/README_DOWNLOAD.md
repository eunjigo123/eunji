# STEP128 제출 ZIP 복구 방법

GitHub의 `2457023_KoEunji_STEP128_FINAL.zip.part00`부터 `part05`까지 6개 파일을 모두 같은 폴더에 내려받습니다.

## Windows PowerShell

```powershell
$out = [System.IO.File]::Create("2457023_KoEunji_STEP128_FINAL.zip")
Get-ChildItem .\2457023_KoEunji_STEP128_FINAL.zip.part* | Sort-Object Name | ForEach-Object {
  $in = [System.IO.File]::OpenRead($_.FullName)
  $in.CopyTo($out)
  $in.Dispose()
}
$out.Dispose()
```

## macOS / Linux

```bash
cat 2457023_KoEunji_STEP128_FINAL.zip.part* > 2457023_KoEunji_STEP128_FINAL.zip
```

완성 ZIP SHA-256:

`ff6a86fb894c2444bfe3c9d6f2aaa4f5ab5c4491dcbe06fb36f8fd10b21d05b7`

