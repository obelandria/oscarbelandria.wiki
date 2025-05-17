Ejecutar los siguientes comandos

```bash
lvremove /dev/pve/data

lvresize -l +100%FREE /dev/pve/root

resize2fs /dev/mapper/pve-root
```

Luego nos vamos a  Centro de Datos y eliminamos el disco Local-LVM

![imagen](https://github.com/user-attachments/assets/a852ef0e-a9d8-4d06-b1d9-8ee752b19ec8)


Luego editamos el local y le decimos que vamos a almacenar de todo

![imagen](https://github.com/user-attachments/assets/a0618d02-6b47-46c0-bf01-35abd0e54bc6)
