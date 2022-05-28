<table>
	<tbody>
		<tr>
			<td colspan="2" align="center"><b>PRUEBAS EXPLORATORIAS SEMANA 1</b></td>
		</tr>
		<tr>
			<td><b>Aplicación bajo pruebas (APB)</b></td>
			<td>Ghost</td>
		</tr>
		<tr>
			<td><b>Versión/Hash commit</b></td>
			<td>Versión: 4.41.3 / Hash del Commit en el repositorio: 2fdf8fd4b6c3f6d094d48df137dcb7a40f797b61</td>
		</tr>
		<tr>
			<td><b>Ambiente de pruebas</b></td>
			<td>Browser: Google Chrome versión 100.0.4896.60 /br 
                            Configuración de la máquina: Windows 10, 2 GB RAM, 1TB Disco duro, Procesador AMD Quad Core, Node v 16.14.2, /br
                            puerto: http://localhost:2368/ghost /br
                            Viewport inicial: Dashboard, enlace: http://localhost:2368/ghost/#/dashboard
                        </td>
		</tr>
	</tbody>
</table>

<table>
	<tbody>
		<tr>
			<td colspan="9"><b>Escenarios de pruebas ejecutados</b></td>
		</tr>
		<tr>
			<td><b>Identificador de la prueba</b></td>
			<td><b>Fecha</b></td>
			<td><b>Autor/Tester</b></td>
			<td><b>Funcionalidad</b></td>
			<td><b>Requerimiento (Func., No func.)</b></td>
			<td><b>Tipo de escenario (Positivo, Negativo, Mix)</b></td>
			<td><b>Nombre del escenario</b></td>
			<td><b>Enlace a video de la prueba</b></td>
			<td><b>Errores encontrados  (Id de las incidencias)</b></td>
		</tr>
		<tr>
			<td>LPt001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Lista de posts</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Filtrar posts por tipo</td>
			<td><a href="https://drive.google.com/file/d/1aZnheEcHoBDuNtVNvYskBKhi5ho2b_F8/view?usp=sharing" title="">https://drive.google.com/file/d/1aZnheEcHoBDuNtVNvYskBKhi5ho2b_F8/view?usp=sharing</a></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>LPt002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Lista de posts</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Filtrar posts por tags</td>
			<td><a href="https://drive.google.com/file/d/1zZFPbuSLCE8ArE-RaMz2GL0qc1KgOeTO/view?usp=sharing" title="">https://drive.google.com/file/d/1zZFPbuSLCE8ArE-RaMz2GL0qc1KgOeTO/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>CPt001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Post</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Crear y publicar un post llenando todos los contenidos</td>
			<td><a href="https://drive.google.com/file/d/1k3_yjji6_o0KEh1o5sjyPSAVJLlE_GM4/view?usp=sharing" title="">https://drive.google.com/file/d/1k3_yjji6_o0KEh1o5sjyPSAVJLlE_GM4/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>CPt002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Post</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Crear un post sin contenido y publicarlo</td>
			<<td><a href="https://drive.google.com/file/d/1XxQD503feHqBLpGrd1NMPGu5-gy31YuW/view?usp=sharing" title="">https://drive.google.com/file/d/1XxQD503feHqBLpGrd1NMPGu5-gy31YuW/view?usp=sharing</a></td></td>
			<td>I1-CPt002</td>
		</tr>
		<tr>
			<td>CPt003</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Post</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Crear un post sin contenido sin publicar</td>
			<<td><a href="https://drive.google.com/file/d/1ruofxCr2RtzkKmFWhAI2Qvz2vkrgnkIR/view?usp=sharing" title="">https://drive.google.com/file/d/1ruofxCr2RtzkKmFWhAI2Qvz2vkrgnkIR/view?usp=sharing</a></td></td>
			<td>I1-CPt003</td>
		</tr>
		<tr>
			<td>EPt001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Post</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Agendar un post no publicado</td>
			<td><a href="https://drive.google.com/file/d/1YTTqkOCGoPNLT6RixrVe5XLLpb6nsjbT/view?usp=sharing" title="">https://drive.google.com/file/d/1YTTqkOCGoPNLT6RixrVe5XLLpb6nsjbT/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>EPt002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Post</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Hacer cambios a un post publicado y salir sin guardar</td>
			<td><a href="https://drive.google.com/file/d/1n_Q76ErT9GPfgQo6Z2wJjpBY7DRwhF0H/view?usp=sharing" title="">https://drive.google.com/file/d/1n_Q76ErT9GPfgQo6Z2wJjpBY7DRwhF0H/view?usp=sharing</a></td></td>
			<td>I1-EPt002</td>
		</tr>
		<tr>
			<td>CPg001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Página</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Crear y publicar una página con título y contenido de texto</td>
			<td><a href="https://drive.google.com/file/d/1z4sZBvML3S13kvL-nVHCL-T_1YlTPunL/view?usp=sharing" title="">https://drive.google.com/file/d/1z4sZBvML3S13kvL-nVHCL-T_1YlTPunL/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>CPg002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Página</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Crear una página sin contenido sin publicar</td>
			<td><a href="https://drive.google.com/file/d/11kO-qajcK6qEd1ql_sD0in-y--OddFSm/view?usp=sharing" title="">https://drive.google.com/file/d/11kO-qajcK6qEd1ql_sD0in-y--OddFSm/view?usp=sharing</a></td></td>
			<td>I1-CPg002</td>
		</tr>
		<tr>
			<td>CPg003</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Página</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Crear una página sin contenido y publicarla</td>
			<td><a href="https://drive.google.com/file/d/1p6k7vg67leJdVSMaWs0p4hGddNwXNkKK/view?usp=sharing" title="">https://drive.google.com/file/d/1p6k7vg67leJdVSMaWs0p4hGddNwXNkKK/view?usp=sharing</a></td></td>
			<td>I1-CPg003</td>
		</tr>
		<tr>
			<td>EPg001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Página</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Editar contenido de una página publicada</td>
			<td><a href="https://drive.google.com/file/d/1hMTMVUkSnI49gLDAzUPpqETVdxxWN4K4/view?usp=sharing" title="">https://drive.google.com/file/d/1hMTMVUkSnI49gLDAzUPpqETVdxxWN4K4/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>EPg002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Página</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Hacer cambios a una página publicada y salir sin guardar</td>
			<td><a href="https://drive.google.com/file/d/1RRpPuHGz6ZUPXEg8edmzs19Dey3BfklP/view?usp=sharing" title="">https://drive.google.com/file/d/1RRpPuHGz6ZUPXEg8edmzs19Dey3BfklP/view?usp=sharing</a></td></td>
			<td>I1-EPg002</td>
		</tr>
		<tr>
			<td>CT001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Tag</td>
			<td>Funcional</td>
			<td>Positivo</td>
			<td>Crear un Tag con nombre y descripción</td>
			<td><a href="https://drive.google.com/file/d/1UEv2VkEytMp2OVnrjYmb0EC_seQfm_kN/view?usp=sharing" title="">https://drive.google.com/file/d/1UEv2VkEytMp2OVnrjYmb0EC_seQfm_kN/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>CT002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Crear Tag</td>
			<td>Funcional</td>
			<td>Mix</td>
			<td>Intentar crear un tag con nombre después de haber intentado guardarlo con el nombre vacío</td>
			<td><a href="https://drive.google.com/file/d/11_p7MbzlGCZH5u-QtG3VnDNsh1WzmmFS/view?usp=sharing" title="">https://drive.google.com/file/d/11_p7MbzlGCZH5u-QtG3VnDNsh1WzmmFS/view?usp=sharing</a></td></td>
			<td>I1-CT002</td>
		</tr>
		<tr>
			<td>ET001</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Tag</td>
			<td>Funcional</td>
			<td>Negativo</td>
			<td>Editar un tag y salir sin guardar los cambios</td>
			<td><a href="https://drive.google.com/file/d/16R1qlLkagtQodLcUjf9WP49qHAXvTLxd/view?usp=sharing" title="">https://drive.google.com/file/d/16R1qlLkagtQodLcUjf9WP49qHAXvTLxd/view?usp=sharing</a></td></td>
			<td>N/A</td>
		</tr>
		<tr>
			<td>ET002</td>
			<td>28/05/2022</td>
			<td>Tester 1</td>
			<td>Editar Tag</td>
			<td>Funcional</td>
			<td>Mix</td>
			<td>Intentar guardar un tag con nombre después de haber intentado guardarlo con el nombre vacío</td>
			<td><a href="https://drive.google.com/file/d/1k82SZWpcPERDVkrqnr-z6AcctGvy8wW9/view?usp=sharing" title="">https://drive.google.com/file/d/1k82SZWpcPERDVkrqnr-z6AcctGvy8wW9/view?usp=sharing</a></td></td>
			<td>I1-ET002 / I2-ET002</td>
		</tr>
	</tbody>
</table>