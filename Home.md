div.table-responsive 响应式表格 响应式滚动条

table.table-striped 隔行换色

form
div.form-group 两个相邻form-group之间会换行并有间距
input.form-control

div.form-inline
对所有子元素的form-control其影响排成一行
	@Execute(validator = false)
	public String excelFileDownloadBukenKaigi() throws Exception{

		FileInputStream is = null;
		Workbook wb = null;
		String filePath = "";
		String fileName = "TargetBukenKaigiList.xlsx";
		int formatRowIdx = 2; // データ部は全て3行目のフォーマットを使用
		int currentRowIdx = 2;

		try {
			List<ActivityHistoryEntity> dataList = new ArrayList<ActivityHistoryEntity>();
			String tarSeq = targetListForm.tarSeq;

			// 物件会議用データを検索
			dataList = targetListService.activityDownloadList(tarSeq);

			// テンプレートファイル読込
			ServletContext application = httpServletRequest.getSession()
					.getServletContext();
			filePath = application.getRealPath("/WEB-INF/data/" + fileName);

			File f = new File(filePath);
			if (!f.exists()) { // ファイルやディレクトリがあるか調べる
				throw new FileNotFoundException();
			}

			is = new FileInputStream(filePath);
			wb = WorkbookFactory.create(is);

			// データテンプレートの確認
			Sheet formatSheet = wb.getSheet("活動一覧");

			Row originalRow = formatSheet.getRow(formatRowIdx);

			int cntSame = 1;
			int serialNo = 1;
			for (int i = 0; i <= dataList.size() - 1 ; i++) {

				ActivityHistoryEntity bukenData = dataList.get(i);

				Row rowDetail = formatSheet.getRow(currentRowIdx);
				if(rowDetail == null){
					rowDetail = formatSheet.createRow(currentRowIdx);
				}
				// 行データを出力
				this.setCellvalue(bukenData.responsible, rowDetail, 4, originalRow);  // 活動名
				this.setCellvalue(bukenData.from, rowDetail, 5, originalRow);  // 日付
				this.setCellvalue(String.valueOf(serialNo), rowDetail, 1, originalRow);  // シリアNo出力
				this.setCellvalue(bukenData.buildingName, rowDetail, 2, originalRow);  // 建築名
				this.setCellvalue(bukenData.address, rowDetail, 3, originalRow);  // 住所

				// 該当レコードのbuildingIdと直後レコートのbuildingIdを比較
				if ((i != dataList.size() - 1) && bukenData.buildingId.equals(dataList.get(i+1).buildingId)) {
					// 結合件数を累加
					cntSame++;
				} else {

					if (cntSame > 1)
					{
						formatSheet.addMergedRegion(new CellRangeAddress(currentRowIdx - cntSame + 1, currentRowIdx, 1, 1));// 建築名列
						formatSheet.addMergedRegion(new CellRangeAddress(currentRowIdx - cntSame + 1, currentRowIdx, 2, 2));// 建築名列
						formatSheet.addMergedRegion(new CellRangeAddress(currentRowIdx - cntSame + 1, currentRowIdx, 3, 3));// 住所列																								// 住所列
					}
					serialNo ++ ;
					cntSame = 1;
				}

				// 次の行番号
				currentRowIdx ++;
			}
		} 

