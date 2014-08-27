```bash
> cd sfd/
> sfd2ap AitonUni.sfd AitonUni.xml
> cd ../graphite/
> make_gdl -a ../sfd/AitonUni.xml -i Aiton_Behaviour.gdl -p 1 ../AitonUni.ttf Aiton_Unicode.gdl
> grcompiler -w3521 Aiton_Unicode.gdl ../AitonUni.ttf ../AitonUni.gr.ttf
```