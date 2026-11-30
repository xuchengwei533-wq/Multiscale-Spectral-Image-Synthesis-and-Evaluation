# LLVIP

LLVIP (A Visible-Infrared Paired Dataset for Low-Light Vision) provides paired visible and infrared images for low-light vision research.

- [Official dataset download](https://github.com/bupt-ai-cz/LLVIP/blob/main/download_dataset.md)
- [Terms of use and license](https://github.com/bupt-ai-cz/LLVIP/blob/main/Term%20of%20Use%20and%20License.md)
- [Paper and citation details](https://github.com/bupt-ai-cz/LLVIP#citation)

The original ZIP is stored in three pieces as Git LFS files. Download all three into the same folder, then join them in order.

- [LLVIP.zip.part01](LLVIP.zip.part01)
- [LLVIP.zip.part02](LLVIP.zip.part02)
- [LLVIP.zip.part03](LLVIP.zip.part03)

**Windows (PowerShell)**

```powershell
$output = [IO.File]::Create((Join-Path (Get-Location) 'LLVIP.zip'))
try {
    foreach ($part in '01', '02', '03') {
        $partStream = [IO.File]::OpenRead((Join-Path (Get-Location) "LLVIP.zip.part$part"))
        try { $partStream.CopyTo($output) }
        finally { $partStream.Dispose() }
    }
}
finally { $output.Dispose() }
Get-FileHash -Algorithm SHA256 -LiteralPath .\LLVIP.zip
```

**Linux or macOS**

```sh
cat LLVIP.zip.part01 LLVIP.zip.part02 LLVIP.zip.part03 > LLVIP.zip
shasum -a 256 LLVIP.zip
```

The reconstructed archive is 4,003,858,172 bytes. Its SHA-256 is `b3b55475c093ac54663c467859eb31a82b840b53a7196ad1887cb547e4518b45`.
