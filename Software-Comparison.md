### Comparison of various Bragg-edge fitting softwares

List of softwares:
[GUI-RITS] : GUI software from J-PARC based on RITS
[nbragg] : Python library from Tsviki based on NCrystal
[iBeatles] : GUI software from SNS based on NCrystal
[ToFImaging] : Python library from PSI
[EasyImaging] : GUI and Python library from ESS using both RITS and NCrystal

| | **GUI-RITS** | **nbrag** | **iBeatles** | **ToFImaging** | **EasyImaging** |
|-|-|-|-|-|
| Python Library                | ❌ | ✅ | ❌ | ✅ | ✅ |
| Grapical User Interface (GUI) | ✅ | ❌ | ✅ | ❌ | ✅ |
| Maintained |                  | ✅ | ✅ | ❌ | ❌ | ✅ |
| Selection of ROI |            | ❌ | ❌ | ✅ | ❌ | ✅ |
| Multiple physics backends     | ❌ | ❌ | ❌ | ❌ | ✅ |
| Multiple fitting engines      | ❌ | ❌ | ❌ | ❌ | ✅ |
| SANS support |                | ❌ | ✅ | ❌ | ❌ | ❌ |

<!--- links --->
[GUI-RITS]: https://mlfinfo.jp/bl22/en/GUI-RITS.html
[nbragg]: https://github.com/TsvikiHirsh/nbragg
[iBeatles]: https://github.com/ornlneutronimaging/iBeatles
[ToFImaging]: https://github.com/neutronimaging/ToFImaging
[EasyImaging]: https://github.com/easyscience/imaging
