Alterações propostas para geração de PDF (Relatório):

1) exportToPDF: passar a usar jsPDF + autoTable, com aplicação de template de primeira página e template de páginas seguintes.
2) getTemplateBgSrc: apontar para /assets/Relatorio.png.
3) getSecondTemplateBgSrc: novo método apontando para /assets/Second page.png.
4) Carregar imagens com utilitário loadImage() para garantir que estão disponíveis antes de desenhar.
5) Tabelas em estilo zebra e margens asseguradas para não ultrapassar o rodapé.