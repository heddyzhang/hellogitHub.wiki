
package jp.co.dnp.wallet.api.mizuho.core.code;

import java.util.HashMap;
import java.util.Map;

/**
 * 取引種類コード
 */
public enum AccountType {

    /**
     * 1：普通預金
     */
    ORDINARY("1","普通"),

    /**
     * 2：当座預金
     */
    CURRENT("2","当座"),

    /**
     * 4：貯蓄預金
     */
    SAVINGS("4","貯蓄"),

    /**
     * 9：その他
     */
    OTHER("9","その他"),

    ;

    private static final Map<String, AccountType> CODE_TO_ENUM_MAP = new HashMap<>();

    static {
        for (AccountType value : values()) {
            CODE_TO_ENUM_MAP.put(value.getCode(), value);
        }
    }

    /** コード値. */
    private String code;

    /**
     * ID
     */
    private final String name;

    /**
     * コンストラクタ.
     *
     * @param c コード値
     */
    private AccountType(final String c,final String name) {
        code = c;
        this.name =name;
    }

    /**
     * コード値を取得します。
     *
     * @return コード値
     */
    public String getCode() {
        return code;
    }

    /**
     * コード値 から enum に変換する
     *
     * <pre>
     * 対応する enum が存在しない場合は null を返す。
     * </pre>
     *
     * @param code コード値
     * @return enum 値
     */
    public static AccountType fromCode(final String code) {
        return CODE_TO_ENUM_MAP.get(code);
    }

    /**
     * NAMEを取得する。
     *
     * @return NAME
     */
    public String getName() {
        return name;
    }

}

package jp.co.dnp.wallet.api;

import java.io.BufferedWriter;
import java.io.ByteArrayInputStream;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.StringWriter;
import java.lang.reflect.Field;
import java.lang.reflect.Modifier;
import java.lang.reflect.Type;
import java.nio.channels.ClosedByInterruptException;
import java.nio.charset.Charset;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.sql.Date;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.Stack;

import javax.servlet.http.HttpServletRequest;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;

import org.apache.commons.lang3.StringUtils;
import org.apache.poi.hssf.usermodel.HSSFCell;
import org.apache.poi.hssf.usermodel.HSSFRow;
import org.apache.poi.hssf.usermodel.HSSFSheet;
import org.apache.poi.hssf.usermodel.HSSFWorkbook;
import org.apache.poi.poifs.filesystem.POIFSFileSystem;
import org.springframework.mock.web.MockHttpServletRequest;
import org.w3c.dom.Document;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;

import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.shoppayment.resparam.IShopPaymentServiceRes;
import sun.reflect.generics.reflectiveObjects.ParameterizedTypeImpl;

public class ReqParamUtils {

    /***/
    private static boolean MODE_DEBUG = false;

    // ---------- 差替え用のリクエストパラメータMapのキー名 ----------
    /** 項目番号のキー名 */
    public static final String COL_NUMBER = "number";

    /** 概要のキー名 */
    public static final String COL_OUTLINE = "outline";

    /** 期待値のキー名 */
    public static final String COL_EXPECT = "expect";

    /** パラメータ名のキー名 */
    public static final String COL_PARAM_NAME = "paramName";

    /** パラメータ値のキー名 */
    public static final String COL_PARAM_VALUE = "paramValue";

    /** パラメータ値のキー名 */
    public static final String COL_ERROR_CODE = "errorCode";

    /** パラメータ値のキー名 */
    public static final String COL_ERROR_MSGE = "errorMsg";

    // ---------- 差替え用のリクエストパラメータカラム位置 ----------
    /** 項目番号のカラム位置 */
    private static final int COL_NO_NUMBER = 0;

    /** 概要のカラム位置 */
    private static final int COL_NO_OUTLINE = 1;

    /** 期待値のカラム位置 */
    private static final int COL_NO_EXPECT = 2;

    /** パラメータ名のカラム位置 */
    private static final int COL_NO_PARAM_NAME = 3;

    /** パラメータ値のカラム位置 */
    private static final int COL_NO_PARAM_VALUE = 4;

    /** パラメータ値のカラム位置 */
    private static final int COL_NO_ERROR_CODE = 5;

    /** パラメータ値のカラム位置 */
    private static final int COL_NO_ERROR_MSG = 6;

    // ---------- デフォルト用のリクエストパラメータカラム位置 ----------
    /** デフォルトのパラメータ名のカラム位置 */
    private static final int DEF_COL_NO_PARAM_NAME = 0;

    /** デフォルトのパラメータ値のカラム位置 */
    private static final int DEF_COL_NO_PARAM_VALUE = 1;

    // ---------- etc ---------------------------------------------
    /** エクセル読み取り最大行数 */
    private static final int MAX_ROW = 60000;

    /** (Null)文字 */
    private static final String NULL_VALUE = "(Null)";

    /** (xml)文字 */
    private static final String XML_VALUE = "(xml)";

    /** デフォルトリクエストパラメータのシート名 */
    private static final String DEFAULT_REQ_SHEET = "default_req_data";

    /** 差替え用リクエストパラメータのシート名 */
    private static final String CHANGE_REQ_SHEET = "change_req_data";

    /**
     * エクセルファイルからデフォルト値を読み込み、Map形式にして返す。
     *
     * @param excelFileName
     * @return
     * @throws Exception
     */
    public static Map<String, String> getDefaultDataFromExcel(
            String excelFileName) throws Exception {

        // Excelワークブック読込
        POIFSFileSystem filein = new POIFSFileSystem(
                new FileInputStream(excelFileName));
        HSSFWorkbook wb = new HSSFWorkbook(filein);
        // シート読込
        HSSFSheet sheet = wb.getSheet(DEFAULT_REQ_SHEET);

        Map<String, String> valueMap = new LinkedHashMap<String, String>();

        for (int i = 1; i <= MAX_ROW; i++) {

            // getNumericCellValueにて数字読込
            HSSFRow row = sheet.getRow(i);

            if (row == null) {
                break;
            }

            HSSFCell paramName = row.getCell(DEF_COL_NO_PARAM_NAME);
            if (paramName == null) {
                break; // paramNameのカラムに空白が見つかればテストはここで終了
            }

            HSSFCell paramValue = row.getCell(DEF_COL_NO_PARAM_VALUE);

            // キーをパラメータ名として値を設定する
            if (paramValue != null) {
                valueMap.put(paramName.getRichStringCellValue().getString(),
                        paramValue.getRichStringCellValue().getString());
            } else {
                valueMap.put(paramName.getRichStringCellValue().getString(),
                        "");
            }
        }

        printDebugForInputParamter(valueMap, "入力(Excel 初期値)");

        return valueMap;

    }

    /**
     * エクセルファイルからデフォルト値を読み込み、Map形式にして返す。
     *
     * @param excelFileName
     * @return
     * @throws Exception
     */
    public static Map<String, String> getDefaultDataFromExcel2(
            String excelFileName) throws Exception {

        // Excelワークブック読込
        POIFSFileSystem filein = new POIFSFileSystem(
                new FileInputStream(excelFileName));
        HSSFWorkbook wb = new HSSFWorkbook(filein);
        // シート読込
        HSSFSheet sheet = wb.getSheet(DEFAULT_REQ_SHEET);

        Map<String, String> valueMap = new LinkedHashMap<String, String>();

        for (int i = 1; i <= MAX_ROW; i++) {

            // getNumericCellValueにて数字読込
            HSSFRow row = sheet.getRow(i);

            if (row == null) {
                break;
            }

            // キー
            HSSFCell paramName = row.getCell(DEF_COL_NO_PARAM_NAME);
            if (paramName == null) {
                break; // paramNameのカラムに空白が見つかればテストはここで終了
            }

            String key = paramName.getRichStringCellValue().getString();
            if (valueMap.containsKey(key)) {
                key = key + "#" + i;
            }

            // 値
            HSSFCell paramValue = row.getCell(DEF_COL_NO_PARAM_VALUE);

            String value = "";
            if (paramValue != null) {
                value = paramValue.getRichStringCellValue().getString();
            }

            valueMap.put(key, value);
        }

        printDebugForInputParamter(valueMap, "入力(Excel 初期値)");

        return valueMap;
    }

    /**
     * デフォルト値の設定
     *
     * @param reqObj
     * @param reqParam
     * @return XMLのキー名（フィールド名）※XMLが無い場合はnullを返す。
     * @throws Exception
     */
    public static String setDefaultReqParam2(Object reqObj,
            Map<String, String> reqParam) throws Exception {
        Set<String> set = reqParam.keySet();
        String xmlStr = "";
        String xmlKeyName = null;

        Stack<String> stack = new Stack<String>();

        for (String key : set) {

            // XML処理中かチェック
            if (xmlKeyName == null) {
                // まだXML処理中ではない場合、値に(xml)が設定されているかチェックする
                if (XML_VALUE.equalsIgnoreCase(reqParam.get(key))) {
                    // 値に(xml)が設定されている場合はそのキーはXMLのフィールド名と認識して
                    // 以降はXMLとして処理する
                    xmlKeyName = key;
                    continue;
                }
            }

            if (xmlKeyName != null) {

                // 出現したkey（タグ）のスペースをみて、閉じるべきタグが有れば閉じる
                for (int i = stack.size(); i > getSpaceCount(key); i--) {
                    xmlStr = xmlStr
                            + stack.pop().replaceFirst("<", "</").trim();
                }

                String val = reqParam.get(key);
                if (val != null && !val.equals("")) {

                    if (!val.equalsIgnoreCase(NULL_VALUE)) {
                        // タグのvalueが(Null)指定だったら、そのタグ自体が存在していないことにする。
                        // 値が入っている時はデータをセットしてタグを閉じる(タグはtrimする。valueはtrimしない)
                        xmlStr = xmlStr + key.trim() + val
                                + key.replaceFirst("<", "</").trim();
                    }

                } else {
                    xmlStr = xmlStr + key.trim();
                    stack.push(key.trim());
                }

            } else {
                // XML処理中ではない場合、単純にフィールドに値を設定する
                Map<String, String> reqMap = new HashMap<>();

                reqMap.put(COL_PARAM_NAME, key);
                reqMap.put(COL_PARAM_VALUE, reqParam.get(key));

                setReqParam(reqObj, reqMap);
            }
        }

        // XMLデータが存在する場合は最後にXMLデータをフィールドに設定する。
        if (xmlKeyName != null) {

            // まだ閉じてないタグはここで全て閉じる
            while (!stack.isEmpty()) {
                xmlStr = xmlStr + stack.pop().replaceFirst("<", "</").trim();
            }

            // XMLのデータをフィールドに設定
            Map<String, String> reqMap = new HashMap<>();

            reqMap.put(COL_PARAM_NAME, xmlKeyName);
            reqMap.put(COL_PARAM_VALUE, xmlStr);
            setReqParam(reqObj, reqMap);
        }

        // 戻り値としてXMLのキー名（フィールド名）を返す。
        return xmlKeyName;

    }

    /**
     * エクセルファイルからデフォルト値を読み込み、MapのLIST形式にして返す。
     *
     * @param excelFileName
     * @return
     * @throws Exception
     */
    public static List<Map<String, String>> getDefaultDataListFromExcel(
            String excelFileName) throws Exception {

        // Excelワークブック読込
        POIFSFileSystem filein = new POIFSFileSystem(
                new FileInputStream(excelFileName));
        HSSFWorkbook wb = new HSSFWorkbook(filein);
        // シート読込
        HSSFSheet sheet = wb.getSheet(DEFAULT_REQ_SHEET);

        List<Map<String, String>> reqlist = new ArrayList<Map<String, String>>();

        for (int i = 1; i <= MAX_ROW; i++) {

            Map<String, String> valueMap = new LinkedHashMap<String, String>();

            // getNumericCellValueにて数字読込
            HSSFRow row = sheet.getRow(i);

            if (row == null) {
                break;
            }

            HSSFCell paramName = row.getCell(DEF_COL_NO_PARAM_NAME);
            if (paramName == null) {
                break; // paramNameのカラムに空白が見つかればテストはここで終了
            }

            HSSFCell paramValue = row.getCell(DEF_COL_NO_PARAM_VALUE);

            // キーをパラメータ名として値を設定する
            if (paramValue != null) {
                valueMap.put(paramName.getRichStringCellValue().getString(),
                        paramValue.getRichStringCellValue().getString());
            } else {
                valueMap.put(paramName.getRichStringCellValue().getString(),
                        "");
            }
            reqlist.add(valueMap);
        }

        if (reqlist != null || !reqlist.isEmpty()) {
            printDebugForInputParamter(reqlist, "入力(Excel 初期値)");
        }

        return reqlist;

    }

    public static List<Map<String, String>> getChangeDataFromExcel(
            String excelFileName) throws Exception {

        // Excelワークブック読込
        POIFSFileSystem filein = new POIFSFileSystem(
                new FileInputStream(excelFileName));
        HSSFWorkbook wb = new HSSFWorkbook(filein);
        // シート読込
        HSSFSheet sheet = wb.getSheet(CHANGE_REQ_SHEET);
        if (null == sheet) {
            System.out.println("パラメータチェック用のシートがありません。\nファイル名:" + excelFileName
                    + "\nシート名:" + CHANGE_REQ_SHEET);
            throw new Exception();
        }

        List<Map<String, String>> reqlist = new ArrayList<Map<String, String>>();

        for (int i = 1; i <= MAX_ROW; i++) {

            Map<String, String> valueMap = new HashMap<String, String>();

            // getNumericCellValueにて数字読込
            HSSFRow row = sheet.getRow(i);

            if (row == null) {
                break;
            }

            HSSFCell number = row.getCell(COL_NO_NUMBER);
            if (number == null) {
                break; // numberのカラムに空白が見つかればテストはここで終了
            }

            // debugPrint("row:"+number.getRichStringCellValue().getString());

            valueMap.put(COL_NUMBER,
                    number.getRichStringCellValue().getString());

            HSSFCell outline = row.getCell(COL_NO_OUTLINE);
            valueMap.put(COL_OUTLINE,
                    outline.getRichStringCellValue().getString());

            HSSFCell expect = row.getCell(COL_NO_EXPECT);
            if (expect.getCellType() == HSSFCell.CELL_TYPE_NUMERIC) {
                valueMap.put(COL_EXPECT,
                        Double.toString(expect.getNumericCellValue()));
            } else {
                valueMap.put(COL_EXPECT,
                        expect.getRichStringCellValue().getString());
            }

            HSSFCell paramName = row.getCell(COL_NO_PARAM_NAME);
            valueMap.put(COL_PARAM_NAME,
                    paramName.getRichStringCellValue().getString());

            HSSFCell paramValue = row.getCell(COL_NO_PARAM_VALUE);
            if (paramValue != null) {
                valueMap.put(COL_PARAM_VALUE,
                        paramValue.getRichStringCellValue().getString());
            } else {
                valueMap.put(COL_PARAM_VALUE, "");
            }

            String paramErrCode = row.getCell(COL_NO_ERROR_CODE)
                    .getRichStringCellValue().getString();
            if (StringUtils.isNotEmpty(paramErrCode)) {
                valueMap.put(COL_ERROR_CODE, paramErrCode);
            } else {
                // パラメータチェック用のシートの不備を指摘するため
                throw new JUnitTestException(
                        "パラメータチェック用のシートにエラーコードが記載されていません。行:" + i);
            }
            String paramErrMsg = row.getCell(COL_NO_ERROR_MSG)
                    .getRichStringCellValue().getString();
            if (StringUtils.isNotEmpty(paramErrMsg)) {
                valueMap.put(COL_ERROR_MSGE, paramErrMsg);
            } else {
                // パラメータチェック用のシートの不備を指摘するため
                throw new JUnitTestException(
                        "パラメータチェック用のシートにエラーメッセージが記載されていません。行:" + i);
            }
            reqlist.add(valueMap);

        }

        // // コンソールへのパラメーターチェック出力処理
        // if (reqlist != null && !reqlist.isEmpty()) {
        // printDebugForInputParamter(reqlist, "入力(Excel 変更値)");
        // }

        return reqlist;

    }

    /**
     * デフォルト値の設定
     *
     * @param reqObj
     * @param reqParam
     * @return XMLのキー名（フィールド名）※XMLが無い場合はnullを返す。
     * @throws Exception
     */
    public static String setDefaultReqParam(Object reqObj,
            Map<String, String> reqParam) throws Exception {
        Set<String> set = reqParam.keySet();
        String xmlStr = "";
        String xmlKeyName = null;

        Stack<String> stack = new Stack<String>();

        for (String key : set) {
            // XML処理中かチェック
            if (xmlKeyName == null) {
                // まだXML処理中ではない場合、値に(xml)が設定されているかチェックする
                if (XML_VALUE.equalsIgnoreCase(reqParam.get(key))) {
                    // 値に(xml)が設定されている場合はそのキーはXMLのフィールド名と認識して
                    // 以降はXMLとして処理する
                    xmlKeyName = key;
                    continue;
                }
            }

            if (xmlKeyName != null) {

                // 出現したkey（タグ）のスペースをみて、閉じるべきタグが有れば閉じる
                for (int i = stack.size(); i > getSpaceCount(key); i--) {
                    xmlStr = xmlStr
                            + stack.pop().replaceFirst("<", "</").trim();
                }

                String val = reqParam.get(key);
                if (val != null && !val.equals("")) {

                    if (!val.equalsIgnoreCase(NULL_VALUE)) {
                        // タグのvalueが(Null)指定だったら、そのタグ自体が存在していないことにする。
                        // 値が入っている時はデータをセットしてタグを閉じる(タグはtrimする。valueはtrimしない)
                        xmlStr = xmlStr + key.trim() + val
                                + key.replaceFirst("<", "</").trim();
                    }

                } else {
                    xmlStr = xmlStr + key.trim();
                    stack.push(key.trim());
                }

            } else {
                // XML処理中ではない場合、単純にフィールドに値を設定する
                Map<String, String> reqMap = new HashMap<>();

                reqMap.put(COL_PARAM_NAME, key);
                reqMap.put(COL_PARAM_VALUE, reqParam.get(key));

                setReqParam(reqObj, reqMap);
            }
        }

        // XMLデータが存在する場合は最後にXMLデータをフィールドに設定する。
        if (xmlKeyName != null) {

            // まだ閉じてないタグはここで全て閉じる
            while (!stack.isEmpty()) {
                xmlStr = xmlStr + stack.pop().replaceFirst("<", "</").trim();
            }

            // XMLのデータをフィールドに設定
            Map<String, String> reqMap = new HashMap<>();

            reqMap.put(COL_PARAM_NAME, xmlKeyName);
            reqMap.put(COL_PARAM_VALUE, xmlStr);
            setReqParam(reqObj, reqMap);
        }

        // 戻り値としてXMLのキー名（フィールド名）を返す。
        return xmlKeyName;

    }

    /**
     * デフォルト値の設定
     *
     * @param reqObj
     * @param reqParam
     * @return XMLのキー名（フィールド名）※XMLが無い場合はnullを返す。
     * @throws Exception
     */
    public static String setDefaultReqParam(Object reqObj,
            List<Map<String, String>> reqParam) throws Exception {
        String xmlStr = "";
        String xmlKeyName = null;

        Stack<String> stack = new Stack<String>();

        for (Map<String, String> reqList : reqParam) {

            Set<String> set = reqList.keySet();
            String key = "";
            for (String tmpKey : set) {
                key = tmpKey;
            }
            String keyValue = reqList.get(key);
            // XML処理中かチェック
            if (xmlKeyName == null) {
                // まだXML処理中ではない場合、値に(xml)が設定されているかチェックする
                if (XML_VALUE.equalsIgnoreCase(keyValue)) {
                    // 値に(xml)が設定されている場合はそのキーはXMLのフィールド名と認識して
                    // 以降はXMLとして処理する
                    xmlKeyName = key;
                    continue;
                }
            }

            if (xmlKeyName != null) {

                // 出現したkey（タグ）のスペースをみて、閉じるべきタグが有れば閉じる
                for (int i = stack.size(); i > getSpaceCount(key); i--) {
                    xmlStr = xmlStr
                            + stack.pop().replaceFirst("<", "</").trim();
                }

                String val = reqList.get(key);
                if (val != null && !val.equals("")) {

                    if (!val.equalsIgnoreCase(NULL_VALUE)) {
                        // タグのvalueが(Null)指定だったら、そのタグ自体が存在していないことにする。
                        // 値が入っている時はデータをセットしてタグを閉じる(タグはtrimする。valueはtrimしない)
                        xmlStr = xmlStr + key.trim() + val
                                + key.replaceFirst("<", "</").trim();
                    }

                } else {
                    xmlStr = xmlStr + key.trim();
                    stack.push(key.trim());
                }

            } else {
                // XML処理中ではない場合、単純にフィールドに値を設定する
                Map<String, String> reqMap = new HashMap<>();

                reqMap.put(COL_PARAM_NAME, key);
                reqMap.put(COL_PARAM_VALUE, keyValue);

                setReqParam(reqObj, reqMap);
            }
        }

        // XMLデータが存在する場合は最後にXMLデータをフィールドに設定する。
        if (xmlKeyName != null) {

            // まだ閉じてないタグはここで全て閉じる
            while (!stack.isEmpty()) {
                xmlStr = xmlStr + stack.pop().replaceFirst("<", "</").trim();
            }

            // XMLのデータをフィールドに設定
            Map<String, String> reqMap = new HashMap<>();

            reqMap.put(COL_PARAM_NAME, xmlKeyName);
            reqMap.put(COL_PARAM_VALUE, xmlStr);
            setReqParam(reqObj, reqMap);
        }

        // 戻り値としてXMLのキー名（フィールド名）を返す。
        return xmlKeyName;

    }

    public static Map<String, String> createReqParam(String key, String value) {

        Map<String, String> map = new HashMap<String, String>();
        map.put(ReqParamUtils.COL_PARAM_NAME, key);
        map.put(ReqParamUtils.COL_PARAM_VALUE, value);
        return map;
    }

    /**
     * 文字列の先頭にある半角スペースの個数を返す
     *
     * @param str
     * @return
     */
    private static int getSpaceCount(String str) {
        for (int i = 0; i < str.length(); i++) {
            if (' ' != str.charAt(i)) {
                // スペース以外の文字が出現した時点で終了。
                // debugPrint("getSpaceCount:"+str+":"+i);
                return i;
            }
        }
        // ここまで来た場合はエラー
        throw new RuntimeException("Fail to getSpaceCount");
    }

    /**
     * パラメータの１要素を設定する。<br>
     * 用途：パラメータの一つを差替えたいときに使用。<br>
     * ※内部でも利用。デフォルトパラメータを生成する際もこの処理を複数回呼び出すことで実現している。<br>
     *
     * @param reqObj
     *            リクエストパラメータのインスタンス（本体APIの場合はMockHttpServletRequestクラスのインスタンス）
     * @param reqParam
     * @throws Exception
     */
    public static void setReqParam(Object reqObj, Map<String, String> reqParam)
            throws Exception {
        setReqParam(reqObj, reqParam, null);
    }

    /**
     * パラメータの１要素を設定する
     *
     * @param reqObj
     * @param reqParam
     * @param xmlFieldName XMLが存在する場合はXMLフィールド名を指定する
     * @throws Exception
     */
    public static void setReqParam(Object reqObj, Map<String, String> reqParam,
            String xmlFieldName) throws Exception {

        if (reqObj instanceof MockHttpServletRequest) {
            // 渡されたオブジェクトがHttpServletRequestであれば専用のやり方でデータを詰め込む
            MockHttpServletRequest httpReq = (MockHttpServletRequest) reqObj;
            setReqParamForHttpServletRequest(httpReq, reqParam, xmlFieldName);
        } else {
            setReqParamForClassField(reqObj, reqParam, xmlFieldName);
        }
    }

    /**
     * パラメータの１要素を設定する
     *
     * @param reqObj
     * @param reqParam
     * @param xmlFieldName XMLが存在する場合はXMLフィールド名を指定する
     * @throws Exception
     */
    private static void setReqParamForClassField(Object reqObj,
            Map<String, String> reqParam, String xmlFieldName)
            throws Exception {

        // reqParamがnullの場合はデフォルトから何も変更しないという意味
        if (reqParam == null) {
            return;
        }

        debugPrint("setReqParamForClassField:" + reqParam);

        // xmlFieldNameに値が入っている場合はXML要素の差替えであると認識する。
        if (xmlFieldName != null && (!"".equals(xmlFieldName))) {
            String paramName = reqParam.get(COL_PARAM_NAME);
            if (paramName.trim().charAt(0) == '<') {

                Class cl = reqObj.getClass();
                Field field = getFieldFromClass(cl, xmlFieldName);
                field.setAccessible(true);

                String newXmlValue = changeXmlElement(paramName,
                        reqParam.get(COL_PARAM_VALUE),
                        (String) field.get(reqObj));
                reqParam.put(COL_PARAM_NAME, xmlFieldName);
                reqParam.put(COL_PARAM_VALUE, newXmlValue);
                debugPrint("Changed xml:" + newXmlValue);
            }
        }

        Class cl = reqObj.getClass();

        // パラメータオブジェクトのprivate変数を読み取る。階層構造が有る場合は最後の要素を取り出す
        String[] strList = getFieldNest(reqParam.get(COL_PARAM_NAME));
        FieldSet fieldSet = getLeafField(reqObj, strList);

        // フィールドにアクセス可能にする
        fieldSet.getField().setAccessible(true);

        if (NULL_VALUE.equalsIgnoreCase(reqParam.get(COL_PARAM_VALUE))) {
            // 「null」を指定する設定がされている場合は、nullをフィールドに設定する
            fieldSet.getField().set(fieldSet.getObject(), null);
        } else {
            // フィールドの型を取得する
            Class clazz = fieldSet.getField().getType();
            String name = clazz.getName();

            if (String.class.getName().equals(name)) {
                // Stringの場合
                try {
                    fieldSet.getField().set(fieldSet.getObject(),
                            reqParam.get(COL_PARAM_VALUE));
                } catch (java.lang.IllegalArgumentException e) {
                    // TODO 自動生成された catch ブロック
                    e.printStackTrace();
                }

            } else if (Integer.class.getName().equals(name)) {
                // Integerの場合
                fieldSet.getField().set(fieldSet.getObject(),
                        Integer.valueOf(reqParam.get(COL_PARAM_VALUE)));

            } else if ("int".equals(name)) {
                // intの場合
                fieldSet.getField().set(fieldSet.getObject(),
                        Integer.valueOf(reqParam.get(COL_PARAM_VALUE)));

            } else if (Date.class.getName().equals(name)) {
                // Dateの場合
                fieldSet.getField().set(fieldSet.getObject(),
                        Date.valueOf(reqParam.get(COL_PARAM_VALUE)));

            } else if ("java.util.List".equals(name)) {
                // List<String>の場合
                List<String> list = new ArrayList<String>();
                list.add(reqParam.get(COL_PARAM_VALUE));
                fieldSet.getField().set(fieldSet.getObject(), list);
            } else {
                throw new Exception("This type is not supported:" + name);
            }
        }
    }

    /**
     * パラメータの１要素を設定する（MockHttpServletRequest用）
     *
     * @param reqObj
     * @param reqParam
     * @param xmlFieldName XMLが存在する場合はXMLフィールド名を指定する
     * @throws Exception
     */
    private static void setReqParamForHttpServletRequest(
            MockHttpServletRequest reqObj, Map<String, String> reqParam,
            String xmlFieldName) throws Exception {

        // reqParamがnullの場合はデフォルトから何も変更しないという意味
        if (reqParam == null) {
            return;
        }

        debugPrint("setReqParamForHttpServletRequest:" + reqParam);

        // xmlFieldNameに値が入っている場合はXML要素の差替えであると認識する。
        if (xmlFieldName != null && (!"".equals(xmlFieldName))) {
            String paramName = reqParam.get(COL_PARAM_NAME);
            if (paramName.trim().charAt(0) == '<') {

                String xml = reqObj.getParameter(xmlFieldName);

                String newXmlValue = changeXmlElement(paramName,
                        reqParam.get(COL_PARAM_VALUE), xml);
                reqParam.put(COL_PARAM_NAME, xmlFieldName);
                reqParam.put(COL_PARAM_VALUE, newXmlValue);
                debugPrint("Changed xml:" + newXmlValue);
            }
        }

        // 指定されたキーと値をリクエストオブジェクトに設定する

        if (NULL_VALUE.equalsIgnoreCase(reqParam.get(COL_PARAM_VALUE))) {
            reqObj.setParameter(reqParam.get(COL_PARAM_NAME), (String) null);
        } else {
            reqObj.setParameter(reqParam.get(COL_PARAM_NAME),
                    reqParam.get(COL_PARAM_VALUE));
        }

    }

    /**
     * 最終端まで行きフィールドを返す。（再帰処理）
     *
     * @param reqObj
     * @param str
     * @return
     * @throws Exception
     */
    private static FieldSet getLeafField(Object reqObj, String[] strList)
            throws Exception {

        debugPrint("getLeafField reqObj:" + reqObj.getClass().getName()
                + " strList:" + strList[0]);

        Class cl = reqObj.getClass();

        if (reqObj instanceof List) {
            List list = (List) reqObj;
            Object item = list.get(0); // リストは１件のみサポート

            // list.add(item);

            Field itemField = getFieldFromClass(item.getClass(), strList[1]);

            FieldSet retField = new FieldSet();
            retField.setField(itemField);
            retField.setObject(item);
            return retField;

        }

        // 基底クラスまでフィールドを探しに行く
        Field field = getFieldFromClass(cl, strList[0]);

        if (strList.length <= 1) {
            FieldSet retField = new FieldSet();
            retField.setField(field);
            retField.setObject(reqObj);
            return retField;
        } else {
            field.setAccessible(true);
            Object obj = field.get(reqObj);
            if (obj == null) {

                if (field.getType() == List.class) {

                    // List<String>の場合
                    if (strList.length == 2) {
                        obj = field.getType().newInstance();
                        field.set(reqObj, obj);

                        // List<String>以外のList<T>の場合
                    } else {

                        // 対象がリストだったら例外的な処理を行う
                        field.getType();
                        Type type = field.getGenericType();

                        if (type instanceof ParameterizedTypeImpl) {

                            ParameterizedTypeImpl ptype = (ParameterizedTypeImpl) type;
                            Type listItemType = ptype
                                    .getActualTypeArguments()[0];
                            String str = listItemType.toString();
                            str = str.replaceFirst("class ", "");

                            // listItemType.
                            // Class listItemClass =
                            // Class.forName(listItemType);

                            Object item = Class.forName(str).newInstance();
                            // Object item =
                            // ModuleRegisterInfoItemDto.class.newInstance();

                            List list = new ArrayList<String>();

                            list.add(item);

                            obj = list;
                            // obj = field.getClass().newInstance();
                            field.set(reqObj, obj);

                            if (strList.length == 2) {

                            } else {

                                Field itemField = getFieldFromClass(
                                        Class.forName(str), strList[2]);

                                FieldSet retField = new FieldSet();
                                retField.setField(itemField);
                                retField.setObject(item);
                                return retField;
                            }
                        }
                    }

                    //
                } else {
                    obj = field.getType().newInstance();
                    field.set(reqObj, obj);
                }

            }

            String[] nextStrList = new String[strList.length - 1];
            for (int i = 1; i < strList.length; i++) {
                nextStrList[i - 1] = strList[i];
            }

            return getLeafField(obj, nextStrList);

        }
    }

    private static class FieldSet {
        private Field field;
        private Object object;

        public Field getField() {
            return field;
        }

        public void setField(Field field) {
            this.field = field;
        }

        public Object getObject() {
            return object;
        }

        public void setObject(Object object) {
            this.object = object;
        }

    }

    /**
     * ピリオド区切りの文字列を文字列配列に分解する
     *
     * @param str
     * @return
     */
    private static String[] getFieldNest(String str) {
        String[] nest = str.split("\\.");
        for (int i = 0; i < nest.length; i++) {
            debugPrint(nest[i]);
        }

        return nest;

    }

    /**
     * 親クラスまで遡ってフィールドを検索する
     *
     * @param clazz
     * @param fieldName
     * @return
     * @throws NoSuchFieldException
     */
    private static Field getFieldFromClass(Class clazz, String fieldName)
            throws NoSuchFieldException {

        debugPrint("getFieldFromClass clazz=" + clazz.getName() + " fieldName="
                + fieldName);

        Field field = null;
        while (clazz != null) {
            try {
                field = clazz.getDeclaredField(fieldName);
                break;
            } catch (NoSuchFieldException e) {
                clazz = clazz.getSuperclass();
            }
        }

        if (field == null) {
            throw new NoSuchFieldException("No such field:" + fieldName);
        }
        return field;
    }

    /**
     * XMLの指定要素を差替えて返す。 同一タグが複数存在する場合は全て同一の値で書き換える。
     *
     * @param tagName "<XXXXX>"の形式でタグ名を指定してもOK
     * @param value
     * @param xml
     * @return 差替え後のXML
     */
    private static String changeXmlElement(String tagName, String value,
            String xml) {

        // 受け取った文字列をトリミングして"<"と">"を除去
        String workTagName = tagName.trim().replaceAll("<", "").replaceAll(">",
                "");

        DocumentBuilderFactory dbfactory = DocumentBuilderFactory.newInstance();
        DocumentBuilder docbuilder;
        try {
            // XML文字列をDocumentオブジェクトにする
            docbuilder = dbfactory.newDocumentBuilder();
            Document doc = docbuilder
                    .parse(new ByteArrayInputStream(xml.getBytes("UTF-8")));

            // 要素を検索する
            NodeList nodeList = doc.getElementsByTagName(workTagName);

            for (int i = 0; i < nodeList.getLength(); i++) {
                debugPrint(nodeList.item(i).getNodeName());
                if (NULL_VALUE.equalsIgnoreCase(value)) {
                    Node node = nodeList.item(i);
                    node.getParentNode().removeChild(node);
                } else {
                    nodeList.item(i).getFirstChild().setNodeValue(value);
                }
            }

            // DocumentオブジェクトをXML文字列に変換して返す。
            StringWriter sw = new StringWriter();
            TransformerFactory tff = TransformerFactory.newInstance();
            Transformer transformer = tff.newTransformer();
            transformer.transform(new DOMSource(doc), new StreamResult(sw));
            String resXml = sw.toString();

            return resXml;

        } catch (Exception e) {
            System.out.println("XML parse error. tagName:" + tagName + " value:"
                    + value + " xml:");
            e.printStackTrace();

            throw new RuntimeException("XML parse error.", e);
        }
    }

    /**
     * XMLから指定タグの値を取得します。<br>
     * 同一名称のタグが複数存在する場合は最初に見つかったタグの値を返します。
     *
     * @param xml
     * @param tagName
     * @return
     */
    public static String getTagValue(String xml, String tagName) {
        DocumentBuilderFactory dbfactory = DocumentBuilderFactory.newInstance();
        DocumentBuilder docbuilder;
        try {
            // XML文字列をDocumentオブジェクトにする
            docbuilder = dbfactory.newDocumentBuilder();
            Document doc = docbuilder
                    .parse(new ByteArrayInputStream(xml.getBytes("UTF-8")));

            // 要素を検索する
            NodeList nodeList = doc.getElementsByTagName(tagName);
            String tagValue = null;

            // 最初にHitした１件とする
            if (nodeList.getLength() > 0) {
                // debugPrint(nodeList.item(0).getNodeName());
                tagValue = nodeList.item(0).getFirstChild().getNodeValue();
            }

            return tagValue;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    /**
     * デバッグ出力用メソッド
     *
     * @param text
     */
    private static void debugPrint(String text) {

        if (MODE_DEBUG) {
            System.out.println(text);
            writeLog(text);
        }
    }

    /**
     * デバッグ出力用メソッド 入力パラメータ用
     *
     * @param reqlist
     */
    private static void printDebugForInputParamter(
            List<Map<String, String>> reqlist, String msg) {

        System.out.println("◆" + msg + ":");
        for (Map<String, String> map : reqlist) {
            for (Map.Entry<String, String> map1 : map.entrySet()) {
                System.out.println(
                        map1.getKey() + ":" + "[" + map1.getValue() + "]");
                writeLog(map1.getKey() + ":" + "[" + map1.getValue() + "]");
            }
        }
        System.out.println(reqlist);
    }

    /**
     * デバッグ出力用メソッド 入力パラメータ用
     *
     * @param valueMap
     */
    private static void printDebugForInputParamter(Map<String, String> valueMap,
            String msg) {

        System.out.println("◆" + msg + ":");

        for (Map.Entry<String, String> map1 : valueMap.entrySet()) {
            System.out
                    .println(map1.getKey() + ":" + "[" + map1.getValue() + "]");
            writeLog(map1.getKey() + ":" + "[" + map1.getValue() + "]");
        }
    }

    /**
     * デバッグ出力用メソッド 入力パラメータ用
     *
     * @param valueMap
     */
    public static void printDebugForInputParameter(Object obj) {
        System.out.println("\n◆入力");
        printDebugForParameter(obj);
    }

    /**
     * デバッグ出力用メソッド 入力パラメータ用
     *
     * @param valueMap
     */
    public static void printDebugForInputChangeParameter(Object obj) {
        System.out.println("\n◆変更後入力値");
        printDebugForParameter(obj);
    }

    /**
     * デバッグ出力用メソッド
     *
     * @param valueMap
     */
    public static void printDebugForExecuteTest() {
        System.out.println("\n◆テスト");
    }

    /**
     * デバッグ出力用メソッド 出力パラメータ用
     *
     * @param valueMap
     */
    public static void printDebugForOutputParameter(Object obj) {
        System.out.println("\n◆結果");
        writeLog("◆結果");
        printDebugForParameter(obj);

    }

    /**
     * デバッグ出力用メソッド パラメータ用
     *
     * @param valueMap
     */
    @SuppressWarnings("unchecked")
    public static void printDebugForParameter(Object obj) {

        if (obj == null) {
            return;
        }

        if (obj instanceof String) {
            System.out.println((String) obj);
            writeLog((String) obj);
            return;
        }

        if (obj instanceof HttpServletRequest) {
            HttpServletRequest request = (HttpServletRequest) obj;
            Map<String, String[]> parameterMap = request.getParameterMap();

            System.out.println("◆入力値変更(Excel):");

            for (Map.Entry<String, String[]> map1 : parameterMap.entrySet()) {

                for (String data : map1.getValue()) {
                    System.out.println(map1.getKey() + ":" + "[" + data + "]");
                    writeLog(map1.getKey() + ":" + "[" + data + "]");
                }

            }
            return;
        }

        // Class entityClass = null;
        // String xml = null;

        // objの親クラスのフィールド
        Class clazz = obj.getClass();

        while (clazz != Object.class) {

            clazz = clazz.getSuperclass();

            Field[] fields = clazz.getDeclaredFields();

            for (Field field : fields) {
                // staticフィールドは対象外
                if (Modifier.isStatic(field.getModifiers())) {
                    continue;
                }
                try {
                    field.setAccessible(true);
                    String name = field.getName();

                    if (-1 < name.indexOf("Date") && field.get(obj) != null) {
                        String dateValue = formmatedDate(field, obj);
                        System.out.println(
                                name + ":[" + field.get(obj) + "]" + dateValue);

                        // } else if (name.equals("entity")) {
                        // entityClass = field.getType();
                        // } else if (name.equals("xml")) {
                        // xml = (String) field.get(obj);

                    } else {
                        System.out.println(name + ":[" + field.get(obj) + "]");
                    }

                } catch (IllegalArgumentException | IllegalAccessException e) {
                    e.printStackTrace();

                }
            }
        }

        // if (null != xml) {
        // try {
        // System.out.println("");
        // JaxbSupport.unmarshal(xml, entityClass);
        // System.out.println("***");
        // } catch (JAXBException e) {
        // e.printStackTrace();
        // }
        // }

        if (obj instanceof IShopPaymentServiceRes) {
            IShopPaymentServiceRes res = (IShopPaymentServiceRes) obj;
            try {
                System.out.println("xml" + ":[");
                System.out.print(res.getXMLResponse());
                System.out.println("]");
            } catch (ApiException e) {
                e.printStackTrace();
            }
        }

        // objクラス以下のフィールド
        printDebugForInputParameterChild(obj, "");
    }

    private static void printDebugForInputParameterChild(Object obj,
            String parentName) {

        if (obj == null) {
            System.out.println(parentName + ":[null]");
            return;
        }

        try {
            // このクラス以下の階層
            Class clazz = obj.getClass();
            Field[] fields = clazz.getDeclaredFields();

            for (Field field : fields) {

                field.setAccessible(true);

                // staticフィールドは対象外
                if (Modifier.isStatic(field.getModifiers())) {
                    continue;
                }

                String name = null;
                if (parentName.equals("")) {
                    name = field.getName();
                } else {
                    name = parentName + "." + field.getName();
                }

                // 文字列
                if (field.getType() == String.class
                        || field.getType() == int.class
                        || field.getType() == long.class
                        || field.getType() == boolean.class
                        || field.getType() == Integer.class
                        || field.getType() == Long.class) {

                    if (-1 < name.indexOf("Date") && field.get(obj) != null) {
                        String dateValue = formmatedDate(field, obj);
                        System.out.println(
                                name + ":[" + field.get(obj) + "]" + dateValue);
                    } else {
                        System.out.println(name + ":[" + field.get(obj) + "]");
                    }

                    // リスト(再帰)
                } else if (field.getType() == List.class) {

                    List list = (List) field.get(obj);
                    if (null != list) {
                        for (int i = 0; i < list.size(); i++) {

                            if (list.get(0) instanceof String) {

                                System.out.println(name + "[" + i + "]" + ":["
                                        + list.get(i) + "]");

                            } else {
                                printDebugForInputParameterChild(list.get(i),
                                        name + "[" + i + "]");
                            }
                        }
                    }

                    // オブジェクト(再帰)
                } else {
                    printDebugForInputParameterChild(field.get(obj), name);
                }

            }
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        }
    }

    private static String formmatedDate(Field field, Object obj)
            throws IllegalArgumentException, IllegalAccessException {
        String name = field.getName();

        String ret = "";

        if (-1 < name.indexOf("Date") && field.get(obj) != null) {

            if (field.get(obj) instanceof String) {
                String value = (String) field.get(obj);

                if (value.length() == 8) {
                    String yyyy = value.substring(0, 4);
                    String mm = value.substring(4, 6);
                    String dd = value.substring(6, 8);

                    ret = "(" + yyyy + "-" + mm + "-" + dd + ")";

                } else if (value.length() == 14) {
                    String yyyy = value.substring(0, 4);
                    String month = value.substring(4, 6);
                    String dd = value.substring(6, 8);
                    String hh = value.substring(8, 10);
                    String min = value.substring(10, 12);
                    String ss = value.substring(12, 14);

                    ret = "(" + yyyy + "-" + month + "-" + dd + " " + hh + ":"
                            + min + ":" + ss + ")";
                }
            } else if (field.get(obj) instanceof Date) {
                SimpleDateFormat sdf = new SimpleDateFormat(
                        "yyyy-MM-dd HH:mm:ss");
                ret = sdf.format((Date) obj);
            }

        }
        return ret;

    }

    /**
     * ログ出力
     *
     * @param text
     */
    private static void writeLog(String text) {
        // ログへ出力
        String LS = System.lineSeparator();

        // ApplicationLogger#init、wallet_webapi_log4j.confの内容が変わった場合、下記修正が必要。
        String filePath = System.getProperty("logFileName") + ".log";

        try (BufferedWriter bw = Files.newBufferedWriter(Paths.get(filePath),
                Charset.defaultCharset(), StandardOpenOption.APPEND)) {

            bw.write(text);
            bw.write(LS);
            bw.flush();
            bw.close();

        } catch (ClosedByInterruptException cbie) {
            //
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
