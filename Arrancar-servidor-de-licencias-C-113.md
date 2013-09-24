Arrancar servidor de licencias de XILINX, ModelSim... 
	Información:	
	Ordenador con IP: antigona2.ii.uam.es
	Usuario: vbox
	Contraseña: virtual.box
	1) Abra una shell y ejecute:
		$ vboxheadless -s "XP License Server" & 
	2) Compruebe que se ha iniciado correctamente ejecutando
		$ rdesktop localhost
	   con este comando se abre en remoto la maquina virtual que contiene el servidor
	3) Ver lista de virtual machines
		$ vboxmanage list runningvms