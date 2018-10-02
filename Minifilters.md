## List_Filters
**Mandatory Parameters:** - <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > List_Filters``

## List_Filter_Instances
**Mandatory Parameters:** Filter Name <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > List_Filter_Instances FileCrypt``

## Detach_Filter
**Mandatory Parameters:** Filter Name, Volume Identifier<br>
**Optional Parameters:** Instance Name <br>
**Examples:** <br/>
``(Tokens)> Detach_Filter vsepflt \Device\HarddiskVolume3``<br>
``(Tokens)> Detach_Filter vsepflt \Device\HarddiskVolumeShadowCopy4``<br>
``(Tokens)> Detach_Filter vsepflt \Device\Mup vsepflt Instance``

## Unload_Filter
**Mandatory Parameters:** Filter Name<br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Unload_Filter FileCrypt``