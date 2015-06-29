```bash
> sfd2ap sfd/AitonUni.src.sfd sfd/AitonUni.src.xml
> make_gdl -a sfd/AitonUni.src.xml -i graphite/Aiton_Behaviour.gdl -p 1 ttf/AitonUni.src.ttf graphite/Aiton_Unicode.gdl
> grcompiler -w3521 graphite/Aiton_Unicode.gdl ttf/AitonUni.src.ttf ttf/AitonUni.gr.ttf
```


```bash
> sfd2ap sfd/AitonUni.src.sfd sfd/AitonUni.src.xml
> make_gdl -a sfd/AitonUni.src.xml -i graphite/Aiton_Behaviour.gdl -p 1 ttf/AitonUni.src.ttf graphite/Aiton_Unicode.gdl
> cd graphite
> grcompiler -w3521 Aiton_Unicode.gdl ../ttf/AitonUni.src.ttf ../ttf/AitonUni.gr.ttf
```