package jp.co.dnp.wallet.api.service.virtualdebit.logic;

import java.sql.Timestamp;
import java.util.List;

import org.hibernate.HibernateException;

import jp.co.dnp.wallet.api.base.logic.resparam.BaseApiLogicRes;
import jp.co.dnp.wallet.api.core.code.CheckUserStateResult;
import jp.co.dnp.wallet.api.core.code.JudgeExternalServiceActiveResult;
import jp.co.dnp.wallet.api.core.code.LinkLiftFlag;
import jp.co.dnp.wallet.api.core.code.MessageCode;
import jp.co.dnp.wallet.api.core.code.PlaceHolderCore;
import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.code.TableUpdateKind;
import jp.co.dnp.wallet.api.core.domain.dao.UserAccountLinkDao;
import jp.co.dnp.wallet.api.core.domain.dao.UserServiceDao;
import jp.co.dnp.wallet.api.core.domain.dao.UserServiceLinkDao;
import jp.co.dnp.wallet.api.core.domain.dao.WalletUserInfoDao;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.domain.database.IHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateTransaction;
import jp.co.dnp.wallet.api.core.domain.entity.UserInfoEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceLinkEntity;
import jp.co.dnp.wallet.api.core.dto.ApiError;
import jp.co.dnp.wallet.api.core.dto.WalletUserInfoDto;
import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.core.lang.DataException;
import jp.co.dnp.wallet.api.core.lang.DnpApiLogicException;
import jp.co.dnp.wallet.api.core.lang.FatalException;
import jp.co.dnp.wallet.api.core.lang.UtilityException;
import jp.co.dnp.wallet.api.core.logic.ILogicRes;
import jp.co.dnp.wallet.api.core.logic.resparam.xmlentity.ResultXmlEntity;
import jp.co.dnp.wallet.api.core.utility.DateUtility;
import jp.co.dnp.wallet.api.core.utility.WalletApiCoreUtility;
import jp.co.dnp.wallet.api.mizuho.core.code.ServiceId;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801UserDao;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiId;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.ReleaseUseInfoLogicResXmlEntity;
import jp.co.dnp.wallet.api.shoppayment.core.code.ShoppaymentMessageCode;

/**
 * サービス解除メインロジッククラス<br>
 */
public class ReleaseUseInfoLogicMainVirualDebit {

    /** エラーコード 901 */
    private static final String ERR_CODE_901 = VirtualdebitApiId.API_ID_31801102
            .getId() + ProcResult.ERROR.getCode();

    /** エラーコード 701 */
    private static final String ERR_CODE_701 = VirtualdebitApiId.API_ID_31801102
            .getId() + ProcResult.RESULT_CODE_701.getCode();

    /**
     * データエラー：外部サービス会員情報取得件数
     */
    private static final String ERR_CODE_90108 = ERR_CODE_901 + "08";

    // ///////////////////////////////////////////////////////
    // 共通処理 BaseServiceLogic からロジックを転記
    // ↓ここから
    /** 外部サービス利用判定 メンテナンス中エラー */
    private static final String CODE_80101 = ProcResult.RESULT_CODE_801
            .getCode() + "01";
    /** 外部サービス利用判定 利用不可エラー */
    private static final String CODE_80301 = ProcResult.RESULT_CODE_803
            .getCode() + "01";
    /** 外部サービス利用判定 データエラー */
    private static final String CODE_90103 = ProcResult.ERROR.getCode() + "03";
    // ↑ここまで

    /**
     * 業務エラー：ウォレット会員不存在
     */
    private static final String ERR_CODE_70102 = ERR_CODE_701 + "02";
    /**
     * 業務エラー：退会者エラー
     */
    private static final String ERR_CODE_70104 = ERR_CODE_701 + "04";
    /**
     * 業務エラー：利用停止エラー
     */
    private static final String ERR_CODE_70106 = ERR_CODE_701 + "06";

    /**
     * データエラー：会員情報存在エラー
     */
    private static final String ERR_CODE_90107 = ERR_CODE_901 + "07";

    /** ロジックレスポンス */
    private BaseApiLogicRes apiRes = null;

    /** アクセストークン */
    // private AccessTokenInfoEntity accessTokenInfoEntity = null;

    /** ウォレット会員ID */
    private String userId = null;

    /**
     * サービス解除メインロジック
     *
     * @return APIレスポンスクラス
     * @throws ApiException APIのExceptionのベースクラス
     */
    public final ILogicRes executeMainLogic() throws ApiException {
        BaseApiLogicRes apiRes = (BaseApiLogicRes) getILogicRes();

        // [内部I/F 2]外部サービスアクティブ判定
        judgeExternalServiceUse(ServiceId.SERVICE_ID_31801.getId());

        PublicHibernateTransaction tran = null;
        PublicHibernateConnection connectionPB = null;

        try {
            // [処理 1]全体スコープのトランザクション開始
            // 全体スコープのコネクションのトランザクションが開始されてなければ開始する。
            tran = (PublicHibernateTransaction) PublicHibernateTransaction
                    .getTransaction();
            tran.beginTransaction();
            connectionPB = (PublicHibernateConnection) HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PUBLIC);

            // [DB取得 1]ウォレット会員情報取得（レコードロック）
            WalletUserInfoDto walletUserInfoDto = getWalletUserInfoDto(
                    this.userId, ERR_CODE_70102, connectionPB);

            // [内部I/F 3]会員状態チェック
            checkUserState(walletUserInfoDto.getUserInfoEntity(),
                    ERR_CODE_70104, ERR_CODE_70106, ERR_CODE_90107);

            // [DB取得 2]会員-サービス紐付け情報の取得（レコードロック）
            UserServiceLinkDao userServiceLinkDao = new UserServiceLinkDao(
                    connectionPB);

            UserServiceLinkEntity userServiceLinkEntity = userServiceLinkDao
                    .getAndLockLinkUserServiceInfo(this.userId,
                            ServiceId.SERVICE_ID_31801.getId());

            // [DB取得 2] の取得件数
            if (userServiceLinkEntity != null) {
                // 1件の場合

                // [DB取得 3]外部サービス会員情報の取得
                UserServiceEntity userServiceEntity = getUserService(
                        connectionPB);
                // 外部サービス会員情報ID取得
                String externalServiceUserId = userServiceEntity
                        .getPrimaryKeys().getExternalServiceUserId();

                // [DB出力 1]会員-サービス紐付け情報の更新
                updateUserServiceLink(connectionPB, this.userId,
                        userServiceLinkEntity);

                // [DB出力 3]サービス別会員情報の削除
                this.deleteServiceUserInfo(connectionPB, externalServiceUserId);
            }

            // [DB出力 2]会員-口座紐付け情報の削除
            this.deleteUserAccountLink(connectionPB, userId,
                    ServiceId.SERVICE_ID_31801.getId());

            // [処理 2]全体スコープをコミット
            tran.commit();
            tran = null;

        } finally {
            // ロールバック
            if (tran != null) {
                tran.rollback();
            }
        }

        // 取得した内容をまとめて戻す
        // 返却値を設定
        ReleaseUseInfoLogicResXmlEntity resEntity = createResponceXmlEntity();
        apiRes.setEntity(resEntity);

        return apiRes;
    }

    /**
     * ロジックレスポンスを取得する。
     *
     * @return ロジックレスポンス
     */
    public final BaseApiLogicRes getILogicRes() {
        return this.apiRes;
    }

    /**
     * ロジックレスポンスを設定する。
     *
     * @param apiRes ロジックレスポンス
     */
    public final void setILogicRes(final BaseApiLogicRes apiRes) {
        this.apiRes = apiRes;
    }

    /**
     * ウォレット会員IDを設定する。
     *
     * @param userId ウォレット会員ID
     */
    public final void setUserId(final String userId) {
        this.userId = userId;
    }

    /**
     * 外部サービス会員情報の取得
     *
     * @param connection コネクション
     * @return 外部サービス会員情報エンティティ
     * @throws ApiException API例外
     */
    private UserServiceEntity getUserService(
            final IHibernateConnection connection) throws ApiException {
        // 外部サービス会員情報取得
        UserServiceDao userServiceDao = new UserServiceDao(connection);
        List<UserServiceEntity> userServiceEntityList = userServiceDao
                .findByUserIdAndExternalServiceId(this.userId,
                        ServiceId.SERVICE_ID_31801.getId());

        if ((userServiceEntityList == null)
                || userServiceEntityList.isEmpty()) {
            // データエラー
            throw new DataException(new ApiError(ERR_CODE_90108,
                    MessageCode.E_00000_001_008.getCode()));

        }
        return userServiceEntityList.get(0); // 先頭1件を返却
    }

    /**
     * 会員-サービス紐付け登録テーブルの更新
     *
     * @param connection コネクション
     * @param userId ウォレット会員ID
     * @param userServiceLinkEntity UserServiceLinkEntity
     */
    private void updateUserServiceLink(final IHibernateConnection connection,
            final String userId,
            final UserServiceLinkEntity userServiceLinkEntity) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        userServiceLinkEntity.setLinkLiftFlag(LinkLiftFlag.UNLINK.getCode());
        userServiceLinkEntity.setModifyDate(nowDate);
        userServiceLinkEntity.setModifyId(userId);
        userServiceLinkEntity.setModifyKind(TableUpdateKind.PERSON.getCode());

        new UserServiceLinkDao(connection).update(userServiceLinkEntity);
    }

    /**
     * サービス別会員情報の削除
     *
     * @param connection DBコネクション
     * @param externalServiceUserId 外部サービス会員情報ID
     * @throws ApiException エラー
     */
    private void deleteServiceUserInfo(final IHibernateConnection connection,
            final String externalServiceUserId) throws ApiException {

        Service31801UserDao dao = new Service31801UserDao(connection);
        dao.deleteByExternalServiceUserId(externalServiceUserId);
    }

    /**
     * 会員-口座紐付け情報の削除
     *
     * @param connection DBコネクション
     * @param userId ウォレット会員ID
     * @param externalServiceId 外部サービスID
     * @throws ApiException エラー
     */
    private void deleteUserAccountLink(final IHibernateConnection connection,
            final String userId, final String externalServiceId)
            throws ApiException {

        UserAccountLinkDao dao = new UserAccountLinkDao(connection);
        dao.deleteByUserIdAndExternalServiceId(userId, externalServiceId);
    }

    /**
     * レスポンス用XML作成
     *
     * @return ReleaseUseInfoLogicResXmlEntity
     */
    private ReleaseUseInfoLogicResXmlEntity createResponceXmlEntity() {

        // レスポンス用のXMLEntityを作成
        ResultXmlEntity resultXmlEntity = new ResultXmlEntity();
        resultXmlEntity.setCode(ProcResult.SUCCESS.getCode());

        ReleaseUseInfoLogicResXmlEntity releaseUseInfoLogicResXmlEntity = new ReleaseUseInfoLogicResXmlEntity();
        // レスポンス共通情報の設定
        releaseUseInfoLogicResXmlEntity.setResultXmlEntity(resultXmlEntity);

        return releaseUseInfoLogicResXmlEntity;
    }

    // ///////////////////////////////////////////////////////
    // ↓以降、共通処理 BaseServiceLogic からロジックを転記
    // ///////////////////////////////////////////////////////

    /**
     * 外部サービス利用判定(外部サービスアクティブ判定)
     * <p>
     * 以下で使用<br>
     * 利用情報新規登録<br>
     * 利用情報紐付け登録<br>
     * <p>
     * チェック内容は以下の通り<br>
     * 80101:メンテナンス中<br>
     * 80301:利用不可状態<br>
     * 90102:データベースエラー<br>
     *
     * @param serviceId サービスID
     * @throws ApiException API例外
     */
    private void judgeExternalServiceUse(final String serviceId)
            throws ApiException {
        IHibernateConnection connection = null;

        try {
            connection = HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PRIVATE);
            this.judgeExternalServiceUse(connection, serviceId);
        } finally {
            // セッションクローズ
            if (connection != null) {
                try {
                    connection.close();
                } catch (HibernateException he) {
                    // Nothing to do...;
                }
            }
        }
    }

    /**
     * 外部サービス利用判定(外部サービスアクティブ判定)
     * <p>
     * 以下で使用<br>
     * 利用情報新規登録<br>
     * 利用情報紐付け登録<br>
     * <p>
     * チェック内容は以下の通り<br>
     * 80101:メンテナンス中<br>
     * 80301:利用不可状態<br>
     * 90102:データベースエラー<br>
     *
     * @param connection コネクション
     * @param serviceId サービスID
     * @throws ApiException API例外
     */
    private void judgeExternalServiceUse(final IHibernateConnection connection,
            final String serviceId) throws ApiException {

        JudgeExternalServiceActiveResult ret;
        try {

            ret = WalletApiCoreUtility.judgeExternalServiceActive(serviceId,
                    connection);
        } catch (UtilityException e) {

            if (e.getUtilResponseCode() == JudgeExternalServiceActiveResult.DATA_ERROR
                    .getCode()) {
                // データエラー
                throw new DataException(new ApiError(
                        VirtualdebitApiId.API_ID_31801102.getId() + CODE_90103,
                        MessageCode.E_00000_001_008.getCode()), e);

            } else {
                // システムエラー
                throw new FatalException(e);
            }
        }
        switch (ret) {

        case SUCCESS: // 正常終了
            break; // ok

        case MAINTENANCE: // メンテナンス中
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_801.getCode(),
                    new ApiError(
                            VirtualdebitApiId.API_ID_31801102.getId()
                                    + CODE_80101,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        case UNAVAILABLE: // 利用不可状態
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_803.getCode(),
                    new ApiError(
                            VirtualdebitApiId.API_ID_31801102.getId()
                                    + CODE_80301,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        default:
            throw new FatalException(Integer.toString(ret.getCode()));
        }
    }

    /**
     * ウォレット会員情報の取得（レコードロック）
     *
     * @param userId ウォレット会員ID
     * @param errCode ウォレット会員情報取得エラー
     * @param connection IHibernateConnection
     * @return WalletUserInfoDto
     * @throws DnpApiLogicException 業務エラー例外
     */
    private WalletUserInfoDto getWalletUserInfoDto(final String userId,
            final String errCode, final IHibernateConnection connection)
            throws DnpApiLogicException {

        WalletUserInfoDao dao = new WalletUserInfoDao(connection);
        WalletUserInfoDto dto = dao.findByUserIdForUpdate(userId);

        // ウォレット会員情報取得件数が0件の場合
        if (dto.getUserInfoEntity() == null) {
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_701.getCode(),
                    new ApiError(errCode,
                            ShoppaymentMessageCode.E_00000_900_018.getCode()));
        }

        // ※端末情報(dto.getUserDeviceInfoEntity())は、後続処理で使わないため存在チェックしない。

        return dto;
    }

    /**
     * 会員状態チェック
     *
     * @param userInfoEntity ウォレット会員情報エンティティ
     * @param withdrawalErrCode 退会エラー
     * @param useStopErrCode 利用停止エラー
     * @param notExistErrCode ウォレット会員情報エラー
     * @throws ApiException API例外
     */
    private void checkUserState(final UserInfoEntity userInfoEntity,
            final String withdrawalErrCode, final String useStopErrCode,
            final String notExistErrCode) throws ApiException {

        CheckUserStateResult ret = WalletApiCoreUtility
                .checkUserState(userInfoEntity);

        switch (ret) {

        case API_AVAILABLE: // API利用可能
            break; // ok

        case WITHDRAWAL: // API利用不可能(退会状態)
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_701.getCode(),
                    new ApiError(withdrawalErrCode,
                            ShoppaymentMessageCode.E_00000_900_019.getCode()));

        case USE_STOP: // API利用不可能(利用停止状態)
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_701.getCode(),
                    new ApiError(useStopErrCode,
                            ShoppaymentMessageCode.E_00000_900_020.getCode()));

        case USER_INFO_NOT_EXIST: // ウォレット会員情報が存在しない
            throw new DataException(new ApiError(notExistErrCode,
                    ShoppaymentMessageCode.E_00000_900_015.getCode(),
                    new Object[] { PlaceHolderCore.PH_WALLET_USER_INFO }));

        default:
            throw new FatalException(Integer.toString(ret.getCode()));
        }
    }
}
package jp.co.dnp.wallet.api.オートデビットカードAPI.サービス解除;

import static org.junit.Assert.*;

import java.io.BufferedReader;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;

import org.junit.Before;
import org.junit.BeforeClass;
import org.junit.Test;

import jp.co.dnp.wallet.api.BaseLogic;
import jp.co.dnp.wallet.api.ReqParamUtils;
import jp.co.dnp.wallet.api.オートデビットカードAPI.VirtualdebitBaseLogic;
import junit.framework.AssertionFailedError;

/**
 * オートデビットカードAPI サービス解除 テストコード
 */
public class オートデビットカード_サービス解除_テスト extends BaseLogic {

    /** ◎データ用パス */
    private static final String TEST_DATA_PATH = "src/test/java/jp/co/dnp/wallet/api/オートデビットカードAPI/サービス解除/";

    /** ◎DB初期データ用CSVディレクトリパス(~文字を設定するとDB初期化は行わない) */
    private static final String DB_DATA_CSV_FILE_PATH = TEST_DATA_PATH
            + "初期データ-テストデータ/";

    /** ◎リクエストパラメータ用エクセルファイル(空文字を設定するとパラメータチェックは行わない) */
    private static final String REQ_PARAM_DATA_XLS_FILE_PATH = TEST_DATA_PATH
            + "オートデビットカード_サービス解除_パラメータ.xls";

    /** ◎期待値のXMLファイル名 */
    private static final String EXPECTED_XML_FILE_000 = TEST_DATA_PATH
            + "オートデビットカード_サービス解除_期待XML_000.XML";

    /** ◎DB更新方法 */
    private static final String DB_CLEAN_INSERT = "DB_CLEAN_INSERT";
    private static final String DB_UPDATE = "DB_UPDATE";

//    @Test
//    public void パラメータチェック() {
//		super.パラメータチェック();
//	}

    /**
     * ◎処理フロー_正常遷移_紐付け状態
     * <pre>
     * レスポンス：正常レスポンス
     *
     * テーブル確認：会員-サービス紐付け情報、会員－口座紐付け情報、サービス別会員情報、API呼び出し履歴
     *
     * </pre>
     */
    @Test
    public void 処理フロー_正常遷移_紐付け状態() {
        try {

            // テスト名を出力
            printMethodName();

            // 比較時、各テーブルで無視するカラム一覧
            Map<String, String[]> ignoreColumns = new HashMap<String, String[]>() {
                {
                    // 会員-サービス紐付け情報
                    put("user_service_link_tbl", new String[] { "MODIFY_DATE" });
                    // 会員－口座紐付け情報
                    put("user_account_link_tbl", new String[] { "MODIFY_DATE" });
                    // サービス別会員情報
                    put("service_31801_user_tbl", new String[] { "MODIFY_DATE" });
                }
            };

            // オートデビットカードAPI呼び出し
            execute(null, EXPECTED_XML_FILE_000, ignoreColumns, null);

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎処理フロー_正常遷移_紐付け解除状態_会員サービス紐付け0件
     * <pre>
     * レスポンス：正常レスポンス
     *
     * テーブル確認：会員－口座紐付け情報、API呼び出し履歴
     *
     * </pre>
     */
    @Test
    public void 処理フロー_正常遷移_紐付け解除状態_会員サービス紐付け0件() {
        try {

            // テスト名を出力
            printMethodName();

            // 比較時、各テーブルで無視するカラム一覧
            Map<String, String[]> ignoreColumns = new HashMap<String, String[]>() {
                {
                    // 会員－口座紐付け情報
                    put("user_account_link_tbl", new String[] { "MODIFY_DATE" });
                }
            };

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_000, ignoreColumns, null);

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎処理フロー_アクセス権なし
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110271001
     * エラーメッセージ：APIを利用できません。APIのスコープはアクセストークンの要求スコープに含まれていません。
     * </pre>
     */
    @Test
    public void 処理フロー_アクセス権なし() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_710, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110271001\t1\tAPIを利用できません。APIのスコープはアクセストークンの要求スコープに含まれていません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎処理フロー_未ログイン状態
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270601
     * エラーメッセージ：APIを利用できません。アクセストークンが存在しません。
     * </pre>
     */
    @Test
    public void 処理フロー_未ログイン状態() {
        try {

            // テスト名を出力
            printMethodName();

            // リクエストパラメータを変更
            List<Map<String, String>> list = new ArrayList<Map<String, String>>();
            list.add(ReqParamUtils.createReqParam("accessToken", "12345567890"));

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_706, null, list);

            // ログ確認
            assertWarnLogPresent("1313180110270601\t1\tAPIを利用できません。アクセストークンが存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎レスポンス_異常遷移
     */
    @Test
    public void レスポンス_異常遷移() {
        try {

            // テスト名を出力
            printMethodName();

            // リクエストパラメータを変更
            List<Map<String, String>> list = new ArrayList<Map<String, String>>();
            list.add(ReqParamUtils.createReqParam("accessToken", "ああ"));

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_401, null, list);

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB取得_サービス前_ウォレット会員情報_該当なし
     * <pre>
     * レスポンス：701
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270101
     * エラーメッセージ：APIを利用できません。対象のウォレット会員が存在しません。
     * </pre>
     */
    @Test
    public void DB取得_サービス前_ウォレット会員情報_該当なし() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270101\t1\tAPIを利用できません。対象のウォレット会員が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB取得_サービス前_ウォレット会員端末情報_該当なし
     * <pre>
     * レスポンス：804
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110280401
     * エラーメッセージ：APIを利用できません。対象のウォレット会員端末情報が存在しません。
     * </pre>
     */
    @Test
    public void DB取得_サービス前_ウォレット会員端末情報_該当なし() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_804, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110280401\t1\tAPIを利用できません。対象のウォレット会員端末情報が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB取得_ウォレット会員情報_該当なし
     * <pre>
     * レスポンス：701
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270102
     * エラーメッセージ：対象のウォレット会員端末情報が存在しません。
     * </pre>
     */
    @Test
    public void DB取得_ウォレット会員情報_該当なし() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270102\t1\t対象のウォレット会員が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB取得_ウォレット会員端末情報_該当なし
     * <pre>
     * レスポンス：
     * テーブル確認：
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110280401
     * エラーメッセージ：APIを利用できません。対象のウォレット会員端末情報が存在しません。
     * </pre>
     */
    @Test
    public void DB取得_ウォレット会員端末情報_該当なし() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_804, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110280401\t1\tAPIを利用できません。対象のウォレット会員端末情報が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB取得_外部サービス会員情報_2件
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290108
     * エラーメッセージ：データエラーが発生しました。
     * </pre>
     */
    @Test
    public void DB取得_外部サービス会員情報_2件() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290108\t1\tデータエラーが発生しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }

    }

    /**
     * DB取得_外部サービス会員情報_該当なし
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290108
     * エラーメッセージ：データエラーが発生しました。
     * </pre>
     */
    @Test
    public void DB取得_外部サービス会員情報_該当なし() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290108\t1\tデータエラーが発生しました。");


            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB出力_サービス前_ウォレット会員端末情報
     * <pre>
     * レスポンス：000
     * テーブル確認：ウォレット会員端末情報
     *
     * エラーレベル：
     * エラーコード：
     * エラーメッセージ：
     * </pre>
     */
    @Test
    public void DB出力_サービス前_ウォレット会員端末情報() {
        try {
            // テスト名を出力
            printMethodName();

            // 比較時、各テーブルで無視するカラム一覧
            Map<String, String[]> ignoreColumns = new HashMap<String, String[]>() {
                {
                    // ウォレット端末情報
                    put("user_device_info_tbl", new String[] { "MODIFY_DATE" });
                }
            };

            // リクエストパラメータを変更
            List<Map<String, String>> list = new ArrayList<Map<String, String>>();
            list.add(ReqParamUtils
                    .createReqParam("applicationVersion", "2.0.0"));

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_000, ignoreColumns, list);

            // 期待DBチェック
            assertColumnEqualsNow("user_device_info_tbl", "MODIFY_DATE");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }



    private class ThreadExe extends Thread {
        private String response;

        public void run() {
            // 本体API呼び出し
            // デフォルトパラメータを取得
            HttpServletRequest request;
            try {

                request = getDefaultHttpServletRequest();

                VirtualdebitBaseLogic api = new VirtualdebitBaseLogic();
                // 実行
                this.response = api.releaseUseInfo(request);

            } catch (Exception e) {
                e.printStackTrace();
                writeLog(e.toString());
                fail();
            }
        }

        public String getResponse() {
            return this.response;
        }
    }

    /**
     * ◎DB出力_同時実行性
     * １リクエスト×３スレッド実行
     */
    @Test
    public void DB出力_同時実行性() {

        // テスト名を出力
        printMethodName();

        try {

            ThreadExe th1 = new ThreadExe();
            ThreadExe th2 = new ThreadExe();
            ThreadExe th3 = new ThreadExe();

            th1.start();
            th2.start();
            th3.start();

            th1.join();
            th2.join();
            th3.join();

            // 比較時、各テーブルで無視するカラム一覧
            Map<String, String[]> ignoreColumns = new HashMap<String, String[]>() {
                {
                    // API呼び出し履歴
                    put("wallet_api_call_hist_tbl", new String[] {
                    		"RESPONSE","TRANSACTION_ID", "EXECUTE_DATE", "REGISTER_DATE", "MODIFY_DATE" });
                    // 会員-サービス紐付け情報
                    put("user_service_link_tbl", new String[] { "MODIFY_DATE",
                            "REGISTER_DATE" });
                }
            };

            // 処理結果期待値チェック
            assertXmlEquals(EXPECTED_XML_FILE_000, th1.getResponse());
            assertXmlEquals(EXPECTED_XML_FILE_000, th2.getResponse());
            assertXmlEquals(EXPECTED_XML_FILE_000, th3.getResponse());

            // 期待DBチェック
            assertDbEqualsCsvBase(TEST_DATA_PATH + "DB出力-同時実行", ignoreColumns);

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB出力_トランザクション処理_ウォレットAPI呼び出し履歴更新失敗
     * <pre>
     * レスポンス：901
     * テーブル確認：ID採番、ウォレット端末情報、会員-サービス紐付け情報、外部サービス情報、
     * 　　　　　　　サービス別会員情報、会員口座情報、会員認証情報、API呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：13131801102901FF
     * エラーメッセージ：データベースの処理に失敗しました。
     * </pre>
     *
     */
    @Test
    public void DB出力_トランザクション処理_ウォレットAPI呼び出し履歴更新失敗() {
        // テスト名を出力
        printMethodName();
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("13131801102901FF\t1\tデータベースの処理に失敗しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
    writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎DB出力_トランザクション処理_ウォレットAPI呼び出し履歴更新失敗_業務エラー
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：13131801102---01
     * エラーメッセージ：-
     * </pre>
     *
     */
    @Test
    public void DB出力_トランザクション処理_ウォレットAPI呼び出し履歴更新失敗_業務エラー() {
        // テスト名を出力
        printMethodName();
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_801, null, null);

            // ログ確認
            assertWarnLogPresent("13131801102---01\t1\t-");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
    writeLog(e.toString());
            fail();
        }
    }


    /**
     * ◎DB出力_トランザクション処理_DB出力失敗
     * <pre>
     * レスポンス：901
     * テーブル確認：ID採番、ウォレット端末情報、会員-サービス紐付け情報、外部サービス情報、
     * 　　　　　　　サービス別会員情報、会員口座情報、会員認証情報、API呼び出し履歴
     * エラーレベル：
     * エラーコード：
     * エラーメッセージ：
     * </pre>
     *
     */
    @Test
    public void DB出力_トランザクション処理_DB出力失敗() {
        // テスト名を出力
        printMethodName();
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_901, null, null);

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_要バージョンアップエラー
     * <pre>
     * レスポンス：202
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110220201
     * エラーメッセージ：アプリケーションのバージョンアップが必要です。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_要バージョンアップエラー() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_202, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110220201\t1\tアプリケーションのバージョンアップが必要です。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_アプリバージョン文字列不正
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290102
     * エラーメッセージ：アプリケーションバージョンのデータ取得に失敗しました。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_アプリバージョン文字列不正() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290102\t1\tアプリケーションバージョンのデータ取得に失敗しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_アクセストークン期限切れ
     * <pre>
     * レスポンス：706
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270602
     * エラーメッセージ：APIを利用できません。アクセストークンの有効期限が切れています。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_アクセストークン期限切れ() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_706, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270602\t1\tAPIを利用できません。アクセストークンの有効期限が切れています。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_会員状態チェック_退会状態
     * <pre>
     * レスポンス：701
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270103
     * エラーメッセージ：APIを利用できません。対象のウォレット会員は退会済みです。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_会員状態チェック_退会状態() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270103\t1\tAPIを利用できません。対象のウォレット会員は退会済みです。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_会員状態チェック_利用停止状態
     * <pre>
     * レスポンス：701
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270105
     * エラーメッセージ：APIを利用できません。対象のウォレット会員は利用停止中です。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_会員状態チェック_利用停止状態() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270105\t1\tAPIを利用できません。対象のウォレット会員は利用停止中です。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_会員状態チェック_会員不存在
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290105
     * エラーメッセージ：ウォレット会員情報が存在しません。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_会員状態チェック_会員不存在() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290105\t1\tウォレット会員情報が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_アクセス端末チェック_不正端末
     * <pre>
     * レスポンス：806
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110280601
     * エラーメッセージ：APIを利用できません。不正端末からのアクセスです。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_アクセス端末チェック_不正端末() {
        try {

        	// テスト名を出力
            printMethodName();

            // リクエストパラメータを変更
            List<Map<String, String>> list = new ArrayList<Map<String, String>>();
            list.add(ReqParamUtils.createReqParam("deviceId", "invalidKey"));

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_806, null, list);

            // ログ確認
            assertWarnLogPresent("1313180110280601\t1\tAPIを利用できません。不正端末からのアクセスです。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_アクセス端末チェック_端末変更中
     * <pre>
     * レスポンス：201
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110220101
     * エラーメッセージ：APIを利用できません。対象のウォレット会員は端末変更中です。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_アクセス端末チェック_端末変更中() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_201, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110220101\t1\tAPIを利用できません。対象のウォレット会員は端末変更中です。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_サービス前_アクセス端末チェック_登録端末情報不存在
     * <pre>
     * レスポンス：201
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290106
     * エラーメッセージ：登録端末情報が存在しません。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_アクセス端末チェック_登録端末情報不存在() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290106\t1\t登録端末情報が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_外部サービス_メンテナンス中
     * <pre>
     * レスポンス：801
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110280101
     * エラーメッセージ：外部サービスは利用できません。（サービスID：31801）
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_外部サービス_メンテナンス中() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_801, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110280101\t1\t外部サービスは利用できません。（サービスID：31801）");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());

            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_外部サービス_利用不可
     * <pre>
     * レスポンス：803
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110280301
     * エラーメッセージ：外部サービスは利用できません。（サービスID：31801）
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_外部サービス_利用不可() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_803, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110280301\t1\t外部サービスは利用できません。（サービスID：31801）");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_外部サービス_データエラー
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290103
     * エラーメッセージ：データエラーが発生しました。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_外部サービス_データエラー() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290103\t1\tデータエラーが発生しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_会員状態チェック_退会状態
     * <pre>
     * レスポンス：701
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270104
     * エラーメッセージ：対象のウォレット会員は退会済みです。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_会員状態チェック_退会状態() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270104\t1\t対象のウォレット会員は退会済みです。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
    writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_会員状態チェック_利用停止状態
     * <pre>
     * レスポンス：701
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：ERROR
     * エラーコード：1313180110270106
     * エラーメッセージ：対象のウォレット会員は利用停止中です。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_会員状態チェック_利用停止状態() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(DB_UPDATE, EXPECTED_XML_FILE_701, null, null);

            // ログ確認
            assertWarnLogPresent("1313180110270106\t1\t対象のウォレット会員は利用停止中です。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
    writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎エラーメッセージ網羅_会員状態チェック_会員不存在
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290107
     * エラーメッセージ：対象のウォレット会員が存在しません。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_会員状態チェック_会員不存在() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290107\t1\t対象のウォレット会員が存在しません。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }






    /**
     * ◎エラーメッセージ網羅_サービス前_トランザクションID採番_ID採番情報取得エラー
     * <pre>
     * レスポンス：901
     * テーブル確認：ウォレットAPI呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：1313180110290120
     * エラーメッセージ：トランザクションID採番情報を取得できませんでした。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_サービス前_トランザクションID採番_ID採番情報取得エラー() {
        try {

            // テスト名を出力
            printMethodName();

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("1313180110290120\t1\tトランザクションID採番情報を取得できませんでした。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    /**
     * ◎【手動】エラーメッセージ網羅_データベースエラー
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：13131801102901FF
     * エラーメッセージ：データベースの処理に失敗しました。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_データベースエラー() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(null, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("13131801102901FF\t1\tデータベースの処理に失敗しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }


    /**
     * ◎【手動】エラーメッセージ網羅_システムエラー
     * <pre>
     * レスポンス：901
     * テーブル確認：API呼び出し履歴
     *
     * エラーレベル：FATAL
     * エラーコード：13131801102999FF
     * エラーメッセージ：システムエラーが発生しました。
     * </pre>
     */
    @Test
    public void エラーメッセージ網羅_システムエラー() {
        try {

            // テスト名を出力
            printMethodName();

            // 手動実行
            writeLog("-------------------【手動実行】-------------------");

            // オートデビットカード呼び出し
            execute(DB_CLEAN_INSERT, EXPECTED_XML_FILE_901, null, null);

            // ログ確認
            assertErrorLogPresent("13131801102999FF\t1\tシステムエラーが発生しました。");

            // 実行結果
            loggingProcessResult("OK");
        } catch (Exception e) {
            e.printStackTrace();
            writeLog(e.toString());
            fail();
        }
    }

    // -----------------------------------------------------------------------------------------------

    /**
     * ◎オートデビットカードAPI呼び出し
     */
    protected String execute(HttpServletRequest request) {
        String response = null;
        try {

            VirtualdebitBaseLogic api = new VirtualdebitBaseLogic();
            // 実行
            response = api.releaseUseInfo(request);

        } catch (Throwable e) {
            e.printStackTrace();
            fail();
        }
        // レスポンスのログ出し
        ReqParamUtils.printDebugForOutputParameter(response);
        return response;
    }

    /**
     * ◎オートデビットカードAPI呼び出し
     *
     * @param expectedXml 期待値
     * @param ignoreColsMap 期待結果DBと比較する際に無視する項目
     * @param reqChange 変更するリクエストパラメータ
     * @return
     */
    protected String execute(String dbChange, String expectedXml,
            Map<String, String[]> ignoreColsMap,
            List<Map<String, String>> reqChange) {
        String response = null;

        try {

            // ログ検証開始
            startLogCheck();

            // DB更新処理
            if (dbChange != null) {
                if (DB_UPDATE.equals(dbChange)) {
                    initializeDataCsv();
                } else if (DB_CLEAN_INSERT.equals(dbChange)) {
                    initializeDataCleanCsv();
                }
            }

            // デフォルトパラメータを取得
            HttpServletRequest request = getDefaultHttpServletRequest();

            // 変更用パラメータがセットされている場合は、その内容でリクエストパラメータを更新する。
            if (reqChange != null) {
                for (Map<String, String> reqChgParam : reqChange) {
                    ReqParamUtils.setReqParam(request, reqChgParam,
                            getXmlFieldName());
                }

                ReqParamUtils.printDebugForInputChangeParameter(request);
            }

            // スタブ更新
            initializeDataStub();

            VirtualdebitBaseLogic api = new VirtualdebitBaseLogic();
            // 実行
            response = api.releaseUseInfo(request);

            // 処理結果期待値チェック
            assertXmlEquals(expectedXml, response);

            // 期待DBチェック
            assertDbEqualsCsv(ignoreColsMap);

            // API呼び出し履歴チェック
            assertCallHistEquals(response);

            // レスポンスのログ出し
            ReqParamUtils.printDebugForOutputParameter(response);

        } catch (Throwable e) {
            e.printStackTrace();
            writeLog(e.toString());

            // 実行結果
            loggingProcessResult("NG");

            fail();
        }finally {
            // スタブファイルのリストア
            restoreDirectStub();
        }

        return response;
    }

    /**
     * DBチェック(CSV - DB)
     *
     * @param ignoreColsMap 期待結果DBと比較する際に無視する項目
     */
    public void assertDbEqualsCsv(Map<String, String[]> ignoreColsMap) {
        String testData = getTestDataFullPathForBaseLogic();

        assertDbEqualsCsvBase(testData, ignoreColsMap);
    }

    /**
     * DBチェック(CSV - DB)
     *
     * @param ignoreColsMap 期待結果DBと比較する際に無視する項目
     */
    public void assertDbEqualsCsvBase(String testData,
            Map<String, String[]> ignoreColsMap) {

        if (Files.exists(Paths.get(testData + "/期待DB"))) {
            if (Files.exists(Paths.get(testData + "/期待DB/table-ordering.txt"))) {
                // System.out.println("DBチェック(CSV - DB)：" + testData);
                try (BufferedReader br = Files.newBufferedReader(
                        Paths.get(testData + "/期待DB/table-ordering.txt"),
                        StandardCharsets.UTF_8)) {

                    String tablename = null;

                    while ((tablename = br.readLine()) != null) {
                        assertDbEqualsCsv(testData + "/期待DB", tablename,
                                ignoreColsMap.get(tablename));
                    }
                    writeLog("--- 出力DB 確認結果 @【OK】");
                } catch (AssertionFailedError e) {
                    throw e;
                } catch (Throwable t) {
                    t.printStackTrace();
                    fail();

                }

            } else {
                fail();
            }
        }
    }

    /**
     * API呼び出し履歴のレスポンス登録内容をチェックする。
     *
     * @param res 比較対象のレスポンス情報
     */
    public void assertCallHistEquals(String res) {
        try {
            // メソッド名取得
            String testData = getTestDataFullPathForBaseLogic();
            String tablename = "wallet_api_call_hist_tbl";
            if (Files.exists(Paths.get(testData + "/期待DB_API履歴"))) {
                // System.out.println("DBチェック(API呼び出し履歴)：" + testData);
                // 比較時、無視するカラム一覧
                String[] ignoreColumns = { "EXECUTE_DATE", "RESPONSE",
                        "REGISTER_DATE", "MODIFY_DATE" };

                // 期待DBチェック
                assertDbEqualsCsv(testData + "/期待DB_API履歴", tablename,
                        ignoreColumns);

                assertColumnEquals(new String[] { res }, tablename, "RESPONSE");
                assertColumnEqualsNow(tablename, "EXECUTE_DATE");
                assertColumnEqualsNow(tablename, "REGISTER_DATE");
                assertColumnEqualsNow(tablename, "MODIFY_DATE");

                writeLog("--- 出力DB(API呼び出し履歴) 確認結果 @【OK】");
            }
        } catch (AssertionFailedError e) {
            throw e;
        } catch (Throwable t) {
            t.printStackTrace();
            fail();

        }
    }

    // -----------------------------------------------------------------------------------------------
    /**
     * データ更新(レコードアップデート)(個別CSVファイル)
     *
     * @param testId
     * @return
     * @throws Exception
     */
    private void initializeDataCsv() throws Exception {

        try {

            // メソッドと同名のフォルダがある場合は、そのデータでDBを更新する。
            String testData = getTestDataFullPathForBaseLogic();

            // テストデータ設定
            dbSetUpCsv(testData + "/テストデータ/データ更新/");

        } catch (Throwable e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * データ更新(テーブル洗い替え)(個別CSVファイル)
     *
     * @param testId
     * @return
     * @throws Exception
     */
    private void initializeDataCleanCsv() throws Exception {

        try {

            // メソッドと同名のフォルダがある場合は、そのデータでDBを更新する。
            String testData = getTestDataFullPathForBaseLogic();

            // テストデータ設定
            dbCleanSetUpCsv(testData + "/テストデータ/データ洗い替え/");

        } catch (Throwable e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * データ更新(テーブル洗い替え)(個別CSVファイル)
     *
     * @param testId
     * @return
     * @throws Exception
     */
    private void initializeDataStub() throws Exception {

        try {

            // スタブファイルの用意
            // スタブファイルがある場合はスタブディレクトリーにコピーする。
            String testData = getTestDataFullPathForBaseLogic();
            if (Files.exists(Paths.get(testData + "/スタブ/"))) {
                copyDirectStub(testData + "/スタブ/");
            }

            // スタブファイルの用意
            // スタブファイルがある場合はスタブディレクトリーにコピーする。
            if (Files.exists(Paths.get(testData + "/スタブ_TOKEN/"))) {
                copyDirectStubToken(testData + "/スタブ_TOKEN/");
            }

        } catch (Throwable e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * このクラスのテスト実行前にDB初期化処理を行う。<br>
     * ※このメソッドは個々のテストで変更する必要はありません。
     *
     * @throws Exception
     */
    @BeforeClass
    public static void before() throws Exception {
        try {
            init();
            dbTruncateCsv(DB_DATA_CSV_FILE_PATH);
            dbSetUpCsv(DB_DATA_CSV_FILE_PATH);
        } catch (Exception e1) {
            e1.printStackTrace();
            fail(e1.getMessage());
            return;
        }
    }

    /**
     * このクラスのテスト毎の処理前にDB初期化処理を行う。<br>
     */
    @Before
    public void beforeMethod() throws Exception {
        try {
            dbTruncateCsv(DB_DATA_CSV_FILE_PATH);
            dbSetUpCsv(DB_DATA_CSV_FILE_PATH);
        } catch (Exception e1) {
            e1.printStackTrace();
            fail(e1.getMessage());
            return;
        }
    }


    /**
     * パラメータのエクセルファイルパスを返す。<br>
     * ※このメソッドは個々のテストで変更する必要はありません。
     *
     * @see jp.co.dnp.wallet.api.BaseLogic#getParamDataXlsFilePath()
     */
    @Override
    protected String getParamDataXlsFilePath() {
        return REQ_PARAM_DATA_XLS_FILE_PATH;
    }
}
package jp.co.dnp.wallet.api;

import static org.junit.Assert.*;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;
import java.io.StringReader;
import java.net.InetAddress;
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;
import java.nio.file.FileSystem;
import java.nio.file.FileSystems;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.nio.file.StandardOpenOption;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Date;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.stream.Stream;

import javax.servlet.http.HttpServletRequest;
import javax.xml.bind.DatatypeConverter;

import org.apache.commons.lang3.ArrayUtils;
import org.apache.commons.lang3.StringUtils;
import org.custommonkey.xmlunit.DetailedDiff;
import org.custommonkey.xmlunit.Diff;
import org.custommonkey.xmlunit.Difference;
import org.custommonkey.xmlunit.XMLAssert;
import org.custommonkey.xmlunit.XMLUnit;
import org.dbunit.Assertion;
import org.dbunit.database.IDatabaseConnection;
import org.dbunit.dataset.DataSetException;
import org.dbunit.dataset.IDataSet;
import org.dbunit.dataset.ITable;
import org.dbunit.dataset.ITableIterator;
import org.dbunit.dataset.ReplacementDataSet;
import org.dbunit.dataset.ReplacementTable;
import org.dbunit.dataset.csv.CsvDataSet;
import org.dbunit.dataset.excel.XlsDataSet;
import org.dbunit.operation.DatabaseOperation;
import org.junit.Test;
import org.seasar.framework.container.factory.SingletonS2ContainerFactory;
import org.springframework.mock.web.MockHttpServletRequest;
import org.xml.sax.SAXException;

import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.logic.IRes;
import jp.co.dnp.wallet.api.core.setting.ApplicationConfig;
import jp.co.dnp.wallet.api.core.setting.SettingProperty;
import jp.co.dnp.wallet.api.core.utility.logger.ApplicationLogger;
import junit.framework.ComparisonFailure;

/**
 * 各テストの基底クラス
 *
 * @author cC17710
 */
abstract public class BaseLogic {

    // --------------------------------------------------------------------------------
    private static final String DB_DATA_DEFAULT_ROOT = "src/test/java/jp/co/dnp/wallet/api/DB共通/";

    private static final String XML_DATA_DEFAULT_ROOT = "src/test/java/jp/co/dnp/wallet/api/XML共通/";

//    private static final String STUB_DATA_DEFAULT_ROOT = "src/test/java/jp/co/dnp/wallet/api/スタブ共通/";

    /**
     * デフォルトセット オート口座、デビットカード、みずほダイレクトの利用情報紐付け済み
     */
    public static final String TEST_DATA_PATH_DEFAULT1 = DB_DATA_DEFAULT_ROOT
            + "デフォルトセット-1/";
    public static final String DB_DATA_XLS_FILE_PATH_DEFAULT1 = TEST_DATA_PATH_DEFAULT1
            + "テストデータ.xls";

    /** 履歴クリアセット */
    public static final String TEST_DATA_PATH_DEFAULT1_CLEAR = DB_DATA_DEFAULT_ROOT
            + "デフォルトセット-1_クリアセット/";
    public static final String DB_DATA_XLS_FILE_PATH_DEFAULT1_CLEAR = TEST_DATA_PATH_DEFAULT1_CLEAR
            + "テストデータ.xls";

    /** 対象ログファイル */
    private Path logFile;

    /** ログ検証開始行 */
    private long startLine;

    /** 検証で合致したログ行データ */
    private List<String> assertLines = new ArrayList<String>();

    /**
     * 期待値XML
     */
    protected static final String EXPECTED_XML_FILE_201 = XML_DATA_DEFAULT_ROOT
            + "XML_201.xml";
    protected static final String EXPECTED_XML_FILE_202 = XML_DATA_DEFAULT_ROOT
            + "XML_202.xml";
    protected static final String EXPECTED_XML_FILE_401 = XML_DATA_DEFAULT_ROOT
            + "XML_401.xml";
    protected static final String EXPECTED_XML_FILE_503 = XML_DATA_DEFAULT_ROOT
            + "XML_503.xml";
    protected static final String EXPECTED_XML_FILE_504 = XML_DATA_DEFAULT_ROOT
            + "XML_504.xml";
    protected static final String EXPECTED_XML_FILE_505 = XML_DATA_DEFAULT_ROOT
            + "XML_505.xml";
    protected static final String EXPECTED_XML_FILE_506 = XML_DATA_DEFAULT_ROOT
            + "XML_506.xml";
    protected static final String EXPECTED_XML_FILE_511 = XML_DATA_DEFAULT_ROOT
            + "XML_511.xml";
    protected static final String EXPECTED_XML_FILE_513 = XML_DATA_DEFAULT_ROOT
            + "XML_513.xml";
    protected static final String EXPECTED_XML_FILE_515 = XML_DATA_DEFAULT_ROOT
            + "XML_515.xml";
    protected static final String EXPECTED_XML_FILE_701 = XML_DATA_DEFAULT_ROOT
            + "XML_701.xml";
    protected static final String EXPECTED_XML_FILE_609 = XML_DATA_DEFAULT_ROOT
            + "XML_609.xml";
    protected static final String EXPECTED_XML_FILE_610 = XML_DATA_DEFAULT_ROOT
            + "XML_610.xml";
    protected static final String EXPECTED_XML_FILE_612 = XML_DATA_DEFAULT_ROOT
            + "XML_612.xml";
    protected static final String EXPECTED_XML_FILE_613 = XML_DATA_DEFAULT_ROOT
            + "XML_613.xml";
    protected static final String EXPECTED_XML_FILE_614 = XML_DATA_DEFAULT_ROOT
            + "XML_614.xml";
    protected static final String EXPECTED_XML_FILE_703 = XML_DATA_DEFAULT_ROOT
            + "XML_703.xml";
    protected static final String EXPECTED_XML_FILE_705 = XML_DATA_DEFAULT_ROOT
            + "XML_705.xml";
    protected static final String EXPECTED_XML_FILE_706 = XML_DATA_DEFAULT_ROOT
            + "XML_706.xml";
    protected static final String EXPECTED_XML_FILE_707 = XML_DATA_DEFAULT_ROOT
            + "XML_707.xml";
    protected static final String EXPECTED_XML_FILE_709 = XML_DATA_DEFAULT_ROOT
            + "XML_709.xml";
    protected static final String EXPECTED_XML_FILE_710 = XML_DATA_DEFAULT_ROOT
            + "XML_710.xml";
    protected static final String EXPECTED_XML_FILE_722 = XML_DATA_DEFAULT_ROOT
            + "XML_722.xml";
    protected static final String EXPECTED_XML_FILE_801 = XML_DATA_DEFAULT_ROOT
            + "XML_801.xml";
    protected static final String EXPECTED_XML_FILE_802 = XML_DATA_DEFAULT_ROOT
            + "XML_802.xml";
    protected static final String EXPECTED_XML_FILE_803 = XML_DATA_DEFAULT_ROOT
            + "XML_803.xml";
    protected static final String EXPECTED_XML_FILE_804 = XML_DATA_DEFAULT_ROOT
            + "XML_804.xml";
    protected static final String EXPECTED_XML_FILE_806 = XML_DATA_DEFAULT_ROOT
            + "XML_806.xml";
    protected static final String EXPECTED_XML_FILE_808 = XML_DATA_DEFAULT_ROOT
            + "XML_808.xml";
    protected static final String EXPECTED_XML_FILE_810 = XML_DATA_DEFAULT_ROOT
            + "XML_810.xml";
    protected static final String EXPECTED_XML_FILE_811 = XML_DATA_DEFAULT_ROOT
            + "XML_811.xml";
    protected static final String EXPECTED_XML_FILE_901 = XML_DATA_DEFAULT_ROOT
            + "XML_901.xml";
    protected static final String EXPECTED_XML_FILE_XXX = XML_DATA_DEFAULT_ROOT
            + "XML_XXX.xml";
    // --------------------------------------------------------------------------------

    public static final String IGNORE_XML_VALUE = "***ignore***";

    public static final String COLUMN_NOT_NULL = "***NOT_NULL***";

    /** NULLデータ置換文字列 */
    public static final String[] NULL_DATA_LABELS = new String[] { "NULL", "null", "", "\"null\"", "\"NULL\"" };

    /** 同時実行繰り返し回数 */
    public static final int CONCURRENCY_COUNT = 3;

    /**
     * 現在時刻の比較で許容する誤差（ミリ秒）
     */
    private static final int MARGIN_NOW = 300000;

    private static String[] MIZUHO_DIRECT_STUB = { "token.txt", "token_ST_CD.txt",
    		"authorize_ST_CD.txt","authorize_REDIRECT-err.txt",
    		"revoke.txt","revoke_ST_CD.txt",
    		"token_reissue.txt","token_reissue_ST_CD.txt",
    		"authorize_REDIRECT.txt","authorize.txt"};

    private static String[] MY_JCB_STUB = {  "autoDebit.txt","autoDebit_ST_CD.txt","sleep.txt"};

    private static String[] TSM_STUB = {  "changeCardStatusWallet.txt","changeCardStatusWallet_ST_CD.txt","sleep.txt"};


    /**
     * BasePath。デフォルト値はリソースから持ってくる
     */
    private String basePath = TesterConfig.getInstance().getTestBasePath();
    /**
     * ContextPath。デフォルト値はリソースから持ってくる
     */
    private String contextPath = TesterConfig.getInstance()
            .getTestContextPath();

    private String xmlFieldName;

    private static boolean isInit = false;

    protected static final synchronized void init() throws Exception {

        System.out
                .println("Start contextInitialized --------------------------------------------------------------------------");

        if (!isInit) {

            isInit = true;

            String base = TesterConfig.getInstance().getTestBasePath();
            String cont = TesterConfig.getInstance().getTestContextPath();

            // ベースパス設定
            System.out.println("basePath : " + base);

            // サーブレットコンテキストの取得 コンテキストパスの取得
            System.out.println("contextPath : " + cont);

            // ApplicationConfigをload
            System.out.println("Start ApplicationConfig load");
            if (base != null && 0 < base.length()) {
                ApplicationConfig.setBasePath(base, cont, "FALSE");
            }

            // ApplicationLoggerをload
            System.out.println("Start ApplicationLogger load");
            ApplicationLogger.init(ApplicationConfig.getConfPath());

            // HibernateManagerを初期化
            System.out.println("Start HibernateManager init");
            HibernateManager.init();


            // ログへ出力
            writeLog("--------------------------------------------------------------------------------");
            writeLog("basePath : " + base);
            writeLog("contextPath : " + cont);
            writeLog("Start ApplicationConfig load");
            writeLog("--------------------------------------------------------------------------------");

            // S2コンテナ初期化
            try {
                SingletonS2ContainerFactory.init();
            } catch (UnsupportedOperationException e) {
            }
        }
    }

    /**
     * 文字通り、対象のデータベースを「リフレッシュ」します。既にデータが存在する場合はデータを更新し、存在しない場合は挿入します。
     * テーブルに存在するがデータセットに含まれないデータは何も変化しません。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbSetUpCsv(String filepath) throws Exception {

        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();

            // データセットの取得
            IDataSet dataset = new CsvDataSet(new File(filepath));
            ReplacementDataSet d = new ReplacementDataSet(dataset);

            // 現在日時データ設定
            DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            Date now = new Date();
            d.addReplacementSubstring("now()", df.format(now));
            // NULLデータ設定
            for (String nullLabel : NULL_DATA_LABELS) {
                d.addReplacementObject(nullLabel, null);
            }

            // セットアップ実行
            DatabaseOperation.REFRESH.execute(connection, d);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * 文字通り、対象のデータベースを「リフレッシュ」します。既にデータが存在する場合はデータを更新し、存在しない場合は挿入します。
     * テーブルに存在するがデータセットに含まれないデータは何も変化しません。 now()を現在日時に変更する
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbSetUpSysdateCsv(String filepath) throws Exception {

        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();

            // データセットの取得
            IDataSet dataset = new CsvDataSet(new File(filepath));
            ReplacementDataSet d = new ReplacementDataSet(dataset);

            // 現在日時データ設定
            DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            Date now = new Date();
            d.addReplacementSubstring("now()", df.format(now));
            // NULLデータ設定
            for (String nullLabel : NULL_DATA_LABELS) {
                d.addReplacementObject(nullLabel, null);
            }

            // セットアップ実行
            DatabaseOperation.REFRESH.execute(connection, d);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * データセットで示されているテーブルのすべてのデータを削除します。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbDeleteAllpCsv(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new CsvDataSet(new File(filepath));
            // セットアップ実行
            DatabaseOperation.DELETE_ALL.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * DELETE_ALL処理を実行した後、 INSERT処理を実行します。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbCleanSetUpCsv(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            connection = TesterConfig.getInstance().getTestConnection();
            // データセットの取得
            IDataSet dataset = new CsvDataSet(new File(filepath));
            ReplacementDataSet d = new ReplacementDataSet(dataset);

            // 現在日時データ設定
            DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            Date now = new Date();
            d.addReplacementSubstring("now()", df.format(now));
            // NULLデータ設定
            for (String nullLabel : NULL_DATA_LABELS) {
                d.addReplacementObject(nullLabel, null);
            }

            // セットアップ実行
            DatabaseOperation.CLEAN_INSERT.execute(connection, d);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * データセット内で示されているテーブルそのものを削除します。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbTruncateCsv(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new CsvDataSet(new File(filepath));
            // セットアップ実行
            DatabaseOperation.TRUNCATE_TABLE.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * 文字通り、対象のデータベースを「リフレッシュ」します。既にデータが存在する場合はデータを更新し、存在しない場合は挿入します。
     * テーブルに存在するがデータセットに含まれないデータは何も変化しません。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbSetUp(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new XlsDataSet(new FileInputStream(filepath));
            ReplacementDataSet d = new ReplacementDataSet(dataset);

            // 現在日時データ設定
            DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            Date now = new Date();
            d.addReplacementSubstring("now()", df.format(now));
            // NULLデータ設定
            for (String nullLabel : NULL_DATA_LABELS) {
                d.addReplacementObject(nullLabel, null);
            }

            // セットアップ実行
            DatabaseOperation.REFRESH.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * @param filepath
     * @throws Exception
     */
    protected static void dbCleanSetUp(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new XlsDataSet(new FileInputStream(filepath));
            ReplacementDataSet d = new ReplacementDataSet(dataset);

            // 現在日時データ設定
            DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            Date now = new Date();
            d.addReplacementSubstring("now()", df.format(now));
            // NULLデータ設定
            for (String nullLabel : NULL_DATA_LABELS) {
                d.addReplacementObject(nullLabel, null);
            }

            // セットアップ実行
            DatabaseOperation.CLEAN_INSERT.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * @param filepath
     * @throws Exception
     */
    protected static void dbDelete(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new XlsDataSet(new FileInputStream(filepath));
            // セットアップ実行
            DatabaseOperation.DELETE_ALL.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * データセット内で示されているテーブルそのものを削除します。
     *
     * @param filepath
     * @throws Exception
     */
    protected static void dbTruncate(String filepath) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();
            // データセットの取得
            IDataSet dataset = new XlsDataSet(new FileInputStream(filepath));
            // セットアップ実行
            DatabaseOperation.TRUNCATE_TABLE.execute(connection, dataset);
        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * テーブルにデータをdelete&insertします。<br>
     * Excel、csvの両方が必要ない場合は、nullを引数に設定してください。<br>
     * また、以下の場合も更新されません。
     * <ol>
     * <li>第1引数のExcelパスにファイルが存在しない場合</li>
     * <li>第2引数のcsvパスにtable-ordering.txtが存在しない場合</li>
     * </ol>
     *
     * @param xls
     * @param csv
     * @throws Exception
     */
    protected static void dbCleanUp(String xls, String csv) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();
            PreparedStatement ps = connection.getConnection().prepareStatement(
                    "SET FOREIGN_KEY_CHECKS=0");
            ps.executeQuery();

            boolean existXls = false;
            if (xls != null) {
                File f = new File(xls);
                if (f.exists() && f.isFile()) {
                    existXls = true;
                }
            }
            //
            boolean existCsv = false;
            if (csv != null) {
                File f = new File(csv + "/table-ordering.txt");
                if (f.exists() && f.isFile()) {
                    existCsv = true;
                }
            }

            // データ削除

            IDataSet xlsDs = null;
            IDataSet csvDs = null;

            // Excelのデータ削除
            if (existXls) {
                xlsDs = new XlsDataSet(new FileInputStream(xls));
                DatabaseOperation.DELETE_ALL.execute(connection, xlsDs);
            }

            // csvのデータ削除
            if (existCsv) {
                csvDs = new CsvDataSet(new File(csv));
                DatabaseOperation.DELETE_ALL.execute(connection, csvDs);
            }

            // Excelのデータ追加
            if (existXls) {
                ReplacementDataSet d = new ReplacementDataSet(xlsDs);

                // 現在日時データ設定
                DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
                Date now = new Date();
                d.addReplacementSubstring("now()", df.format(now));
                // NULLデータ設定
                for (String nullLabel : NULL_DATA_LABELS) {
                    d.addReplacementObject(nullLabel, null);
                }

                DatabaseOperation.REFRESH.execute(connection, d);
            }

            if (existCsv) {
                // csvのデータ追加

                ReplacementDataSet d = new ReplacementDataSet(csvDs);

                // 現在日時データ設定
                DateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
                Date now = new Date();
                d.addReplacementSubstring("now()", df.format(now));
                // NULLデータ設定
                for (String nullLabel : NULL_DATA_LABELS) {
                    d.addReplacementObject(nullLabel, null);
                }

                DatabaseOperation.REFRESH.execute(connection, d);
            }

            if (!existXls) {
                System.out.println("※※※※※ ファイルが存在しないため初期化されていません。[Excel] ※※※※※"
                        + xls);
            }
            if (!existCsv) {
                System.out.println("※※※※※ ファイルが存在しないため初期化されていません。[CSV] ※※※※※"
                        + csv);
            }

        } finally {
            if (connection != null) {
                PreparedStatement ps = connection.getConnection()
                        .prepareStatement("SET FOREIGN_KEY_CHECKS=1");
                ps.executeQuery();
                connection.close();
            }
        }
    }

    /**
     * @return basePath
     */
    public final String getBasePath() {
        return basePath;
    }

    /**
     * PasePathを設定する。 デフォルト値で良い場合は設定の必要はない。 設定が必要な場合は、init()を呼ぶ前に本メソッドを呼び出すこと。
     *
     * @param basePath セットする basePath
     */
    public final void setBasePath(final String basePath) {
        this.basePath = basePath;
    }

    /**
     * @return contextPath
     */
    public final String getContextPath() {
        return contextPath;
    }

    /**
     * ContextPathを設定する。 デフォルト値で良い場合は設定の必要はない。
     * 設定が必要な場合は、init()を呼ぶ前に本メソッドを呼び出すこと。
     *
     * @param contextPath セットする contextPath
     */
    public final void setContextPath(final String contextPath) {
        this.contextPath = contextPath;
    }

    /**
     * エクセル記載のテストパターンによる、パラメータチェック系のテスト
     */
    @Test
    public void パラメータチェック() {

        printMethodName();

        String paramFilePath = getParamDataXlsFilePath();

        if (paramFilePath == null || paramFilePath.equals("")) {
            // パラメータチェック用エクセルファイルの配置は必須
            fail();
            return; // 恐らくこのコード（return）は実行されないが、念のため記載しておく。
        }

        // リクエストパラメータ定義
        try {

            List<Map<String, String>> reqData = ReqParamUtils
                    .getChangeDataFromExcel(paramFilePath);

            if (reqData == null) {
                return;
            }


            for (Iterator<Map<String, String>> iterator = reqData.iterator(); iterator
                    .hasNext();) {
                Map<String, String> map = (Map<String, String>) iterator.next();

                // ログ検証開始
                startLogCheck();

                System.out
                        .println("--- パラメータチェック -------------------------------------------------");
                System.out.println("項目:" + map.get(ReqParamUtils.COL_NUMBER));
                System.out.println("期待値:" + map.get(ReqParamUtils.COL_EXPECT));
                System.out.println("項目名:"
                        + map.get(ReqParamUtils.COL_PARAM_NAME));
                System.out.println("項目値:"
                        + map.get(ReqParamUtils.COL_PARAM_VALUE));
                System.out.println("エラーコード : " + map.get(ReqParamUtils.COL_ERROR_CODE));
                System.out.println("メッセージ : " + map.get(ReqParamUtils.COL_ERROR_MSGE));
                System.out.println("");


                // ログへ出力
                writeLog("--- パラメータチェック -------------------------------------------------");
                writeLog("項目:" + map.get(ReqParamUtils.COL_NUMBER));
                writeLog("期待値:" + map.get(ReqParamUtils.COL_EXPECT));
                writeLog("項目名:" + map.get(ReqParamUtils.COL_PARAM_NAME));
                writeLog("項目値:" + map.get(ReqParamUtils.COL_PARAM_VALUE));
                writeLog("エラーコード : " + map.get(ReqParamUtils.COL_ERROR_CODE));
                writeLog("メッセージ : " + map.get(ReqParamUtils.COL_ERROR_MSGE));

                Object res = execute(map); // ResultCodeのチェックしかしないのでIResインターフェースで結果を受け取る


                if (res instanceof IRes) {
                    IRes iRes = (IRes) res;
                    if ("◎".equals(map.get(ReqParamUtils.COL_EXPECT))) {
                        // 期待値がSUCCESSの場合、401以外ならばOKとする
                        assertNotEquals(map.get(ReqParamUtils.COL_NUMBER),
                                ProcResult.RESULT_CODE_401.getCode(),
                                iRes.getResultCode());
                        assertNotEquals(map.get(ReqParamUtils.COL_NUMBER),
                                ProcResult.RESULT_CODE_404.getCode(),
                                iRes.getResultCode());
                    } else {
                        // 期待値がSUCCESS以外の場合、期待値と同じかチェックする
                        assertEquals(map.get(ReqParamUtils.COL_NUMBER),
                                map.get(ReqParamUtils.COL_EXPECT),
                                iRes.getResultCode());
                        assertWarnLogPresent(map.get(ReqParamUtils.COL_ERROR_CODE)+"\t1\t"+map.get(ReqParamUtils.COL_ERROR_MSGE));
                    }
                } else if (res instanceof String) {
                    String resStr = (String) res;
                    String code = ReqParamUtils.getTagValue(resStr, "code");

                    if ("◎".equals(map.get(ReqParamUtils.COL_EXPECT))) {
                        // 期待値がSUCCESSの場合、401以外ならばOKとする
                        assertNotEquals(map.get(ReqParamUtils.COL_NUMBER),
                                ProcResult.RESULT_CODE_401.getCode(), code);
                        assertNotEquals(map.get(ReqParamUtils.COL_NUMBER),
                                ProcResult.RESULT_CODE_404.getCode(), code);
                    } else {
                        // 期待値がSUCCESS以外の場合、期待値と同じかチェックする
                        assertEquals(map.get(ReqParamUtils.COL_NUMBER),
                                map.get(ReqParamUtils.COL_EXPECT), code);
                        assertWarnLogPresent(map.get(ReqParamUtils.COL_ERROR_CODE)+"\t1\t"+map.get(ReqParamUtils.COL_ERROR_MSGE));
                    }
                } else {
                    // それ以外の型は想定外であるためエラーとする。
                    fail();
                }
                System.out.println("パラメータチェックOK");
                writeLog("--- パラメータチェック @【OK】");
            }

        } catch (Throwable e) {
            e.printStackTrace();
            fail();
        }
    }

    public String getXmlFieldName() {
        return xmlFieldName;
    }

    public void setXmlFieldName(String xmlFieldName) {
        this.xmlFieldName = xmlFieldName;
    }

    // -----------------------------------------------------------------------------------
    // 本体APIを使用する場合「execute(HttpServletRequest request)」をオーバライドする。
    // 本体API以外使用の場合「execute( Map<String, String> reqData )」をオーバライドする。
    /**
     * 本体APIを使用する場合には本メソッドをオーバーライドする
     *
     * @param request
     * @return
     */
    protected String execute(HttpServletRequest request) {
        return null;
    }

    /**
     * 指定のパラメータを差替えて処理をAPI呼び出しを行う（Map版）<br>
     * HttpServletRequestのデフォルトパラメータを返す。<br>
     * 本体API以外のパラメータの場合はテストクラスでオーバーライドして使うこと。
     */
    protected Object execute(Map<String, String> reqData) throws Exception {
        // デフォルトパラメータを取得
        HttpServletRequest req = getDefaultHttpServletRequest();
        ReqParamUtils.setReqParam(req, reqData, getXmlFieldName());

        String res = execute(req);

        return res;
    }

    // -----------------------------------------------------------------------------------

    /**
     * デフォルトパラメータ取得
     */
    protected HttpServletRequest getDefaultHttpServletRequest()
            throws Exception {
        return getDefaultHttpServletRequest(getParamDataXlsFilePath());
    }

    protected HttpServletRequest getDefaultHttpServletRequest(String xlsPath)
            throws Exception {
        // リクエスト生成
        MockHttpServletRequest request = new MockHttpServletRequest();

        String xmlFieldName = ReqParamUtils.setDefaultReqParam(request,
                ReqParamUtils.getDefaultDataFromExcel(xlsPath));

        // パラメータにXMLデータが含まれる場合、下記を行わなければならない
        setXmlFieldName(xmlFieldName);

        return request;
    }

    /**
     * デフォルトパラメータ取得 ポートをコンフィグファイルから取得してセットする
     */
    protected HttpServletRequest getDefaultHttpServletSetPortRequest()
            throws Exception {
        return getDefaultHttpServletSetPortRequest(getParamDataXlsFilePath());
    }

    private HttpServletRequest getDefaultHttpServletSetPortRequest(
            String xlsPath) throws Exception {
        // リクエスト生成
        MockHttpServletRequest request = new MockHttpServletRequest();

        String port = ApplicationConfig.getSettingProperty()
                .getStringValueOption(
                        SettingProperty.WALLET_WEB_API_OUTSIDEAPI_PROXY_PORT);

        request.setLocalPort(Integer.parseInt(port));
        request.setServerPort(Integer.parseInt(port));

        String xmlFieldName = ReqParamUtils.setDefaultReqParam(request,
                ReqParamUtils.getDefaultDataFromExcel(xlsPath));

        // パラメータにXMLデータが含まれる場合、下記を行わなければならない
        setXmlFieldName(xmlFieldName);

        return request;
    }

    protected HttpServletRequest getDefaultHttpServletRequestForList()
            throws Exception {
        return getDefaultHttpServletRequestForList(getParamDataXlsFilePath());
    }

    protected HttpServletRequest getDefaultHttpServletRequestForList(
            String xlsPath) throws Exception {
        // リクエスト生成
        MockHttpServletRequest request = new MockHttpServletRequest();

        String xmlFieldName = ReqParamUtils.setDefaultReqParam(request,
                ReqParamUtils.getDefaultDataListFromExcel(xlsPath));

        // パラメータにXMLデータが含まれる場合、下記を行わなければならない
        setXmlFieldName(xmlFieldName);

        return request;
    }

    protected static void assertDbEquals(String expectedXlsFilePath,
            String tableName) {
        assertDbEquals(expectedXlsFilePath, tableName, null);

    }

    /**
     * データベースの状態をチェックする
     *
     * @param expectedXlsFilePath エクセルのファイルパス
     * @param tableName テーブル名
     */
    protected static void assertDbEquals(String expectedXlsFilePath,
            String tableName, String[] ignoreCols) {
        IDatabaseConnection connection = null;
        try {

            // 期待されるデータを取得
            IDataSet expectedDataSet = new XlsDataSet(new FileInputStream(
                    expectedXlsFilePath));
            ITable expectedTable = expectedDataSet.getTable(tableName);

            // NULL値設定
            ReplacementTable replacedTable = new ReplacementTable(expectedTable);
            for (String nullLabel : NULL_DATA_LABELS) {
                replacedTable.addReplacementObject(nullLabel, null);
            }

            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            // 比較する
            if (ignoreCols == null) {
                Assertion.assertEquals(replacedTable, actualTable);
            } else {
                Assertion.assertEqualsIgnoreCols(replacedTable, actualTable,
                        ignoreCols);
            }
        } catch (Exception e) {
            throw new RuntimeException(e);

        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * データベースの特定の日時カラムが一致しないことをチェックする
     *
     * @param tableName テーブル名
     * @param keyName レコードのキー項目名
     * @param key キー値
     * @param col 期待値（一致しないこと）
     * @param colName 期待値の項目名
     */
    protected static void assertKayAndColumnNotEqualsForDate(String tableName,
            String keyName, String key, long col, String colName) {
        IDatabaseConnection connection = null;
        try {
            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            for (int i = 0; i < actualTable.getRowCount(); i++) {
                if (actualTable.getValue(i, keyName).toString().equals(key)) {
                    Date val = (Date) actualTable.getValue(i, colName);
                    assertNotEquals(col, val.getTime());
                }
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * データベースのカラムの状態をチェックする
     *
     * @param expectedCols 対象カラムに対する期待結果配列
     * @param tableName テーブル名
     * @param colName カラム名
     */
    protected static void assertColumnEquals(Object[] expectedCols,
            String tableName, String colName) {
        IDatabaseConnection connection = null;
        try {
            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            // 比較する
            int size = expectedCols.length;
            if (size != actualTable.getRowCount()) {
                throw new ComparisonFailure("row count (table=" + tableName
                        + ")", String.valueOf(size), String.valueOf(actualTable
                        .getRowCount()));
            }
            for (int i = 0; i < size; i++) {
                if (COLUMN_NOT_NULL.equals(expectedCols[i])) {
                    assertNotNull(actualTable.getValue(i, colName));
                } else {
                    assertEquals(expectedCols[i],
                            actualTable.getValue(i, colName));
                }
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * データベースのBLOB型（バイナリ列）カラムの状態をチェックする
     *
     * @param expectedCols 対象カラムに対する期待結果（16進数文字列；0xXXXX...）配列
     * @param tableName テーブル名
     * @param colName カラム名
     */
    protected static void assertBLOBColumnEquals(String[] expectedCols,
            String tableName, String colName) {
        IDatabaseConnection connection = null;
        try {
            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            // 比較する
            int size = expectedCols.length;
            if (size != actualTable.getRowCount()) {
                throw new ComparisonFailure("row count (table=" + tableName
                        + ")", String.valueOf(size), String.valueOf(actualTable
                        .getRowCount()));
            }
            for (int i = 0; i < size; i++) {
                // 0xで始まる場合はトリムする
                if (expectedCols[i].startsWith("0x")) {
                    expectedCols[i] = expectedCols[i].replaceFirst("0x", "");
                }
                byte[] expectedBytes = DatatypeConverter
                        .parseHexBinary(expectedCols[i]);
                byte[] actualBytes = (byte[]) actualTable.getValue(i, colName);
                assertArrayEquals(expectedBytes, actualBytes);
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * データベースのTimestamp型カラムの状態をチェックする
     *
     * @param expectedCols 対象カラムに対する期待結果配列
     * @param tableName テーブル名
     * @param colName カラム名
     */
    protected static void assertColumnEqualsNow(String tableName, String colName) {

        assertColumnEqualsNowSub(tableName, colName, true);
    }

    /**
     * データベースのTimestamp型カラムの状態をチェックする
     *
     * @param expectedCols 対象カラムに対する期待結果配列
     * @param tableName テーブル名
     * @param colName カラム名
     */
    protected static void assertColumnEqualsNotNow(String tableName,
            String colName) {

        assertColumnEqualsNowSub(tableName, colName, false);

    }

    /**
     * データベースのTimestamp型カラムの状態をチェックする
     *
     * @param expectedCols 対象カラムに対する期待結果配列
     * @param tableName テーブル名
     * @param colName カラム名
     */
    protected static void assertColumnEqualsNowSub(String tableName,
            String colName, boolean checkNowExpected) {
        IDatabaseConnection connection = null;
        try {
            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            // 比較する
            int size = actualTable.getRowCount();
            for (int i = 0; i < size; i++) {
                Date actualDate = (Date) actualTable.getValue(i, colName);

                // 期待値と異なる場合例外をスローする。
                if (!(checkNowExpected == checkNow(actualDate.getTime(),
                        MARGIN_NOW))) {
                    SimpleDateFormat sdf = new SimpleDateFormat(
                            "yyyy-MM-dd HH:mm:ss");
                    throw new ComparisonFailure("value (table=" + tableName
                            + ", row=" + i + ", col=" + colName + ")",
                            sdf.format(new Date()), sdf.format(actualDate));
                }
                ;
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * データベースの状態をチェックする
     *
     * @param expectedXlsFilePath CSVのファイルパス
     * @param tableName テーブル名
     */
    protected static void assertDbEqualsCsv(String expectedCsvFilePath,
            String tableName) throws Exception {
        assertDbEqualsCsv(expectedCsvFilePath, tableName, null);
    }

    /**
     * データベースの状態をチェックする
     *
     * @param expectedXlsFilePath CSVのファイルパス
     * @param tableName テーブル名
     */
    protected static void assertDbEqualsCsv(String expectedCsvFilePath,
            String tableName, String[] ignoreCols) throws Exception {
        IDatabaseConnection connection = null;
        try {
            connection = TesterConfig.getInstance().getTestConnection();

            // 期待されるデータを取得
            IDataSet expectedDataSet = new CsvDataSet(new File(
                    expectedCsvFilePath));
            ITable expectedTable = expectedDataSet.getTable(tableName);

            // NULL値設定
            ReplacementTable replacedTable = new ReplacementTable(expectedTable);
            for (String nullLabel : NULL_DATA_LABELS) {
                replacedTable.addReplacementObject(nullLabel, null);
            }

            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            IDataSet databaseDataSet = connection.createDataSet();
            ITable actualTable = databaseDataSet.getTable(tableName);

            // 比較する
            if (ignoreCols == null) {
                Assertion.assertEquals(replacedTable, actualTable);
            } else {
                Assertion.assertEqualsIgnoreCols(replacedTable, actualTable,
                        ignoreCols);
            }
        } catch (Exception e) {
            throw new RuntimeException(e);

        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * DBチェック(CSV - DB)
     *
     * <pre>
     * asesrtDataPathに、table-ordering.txt と csvを配置
     * </pre>
     *
     * @param asesrtDataPath 期待結果DBのCSVファイル配置フォルダパス
     * @param ignoreColsMap 期待結果DBと比較する際に無視する項目
     * @throws Exception
     */
    public void assertDbEqualsAllCsv(String assetDataPath,
            Map<String, String[]> ignoreColsMap) throws Exception {

        final IDataSet csvDs = new CsvDataSet(new File(assetDataPath));
        final ITableIterator iterator = csvDs.iterator();
        while (iterator.next()) {
            final ITable expectedTable = iterator.getTable();

            assertDbEqualsCsv(expectedTable, ignoreColsMap);
        }
    }

    /**
     * データベースの状態をチェックする
     *
     * <pre>
     * 全レコードについてチェック
     * </pre>
     *
     * @param expectedTable 期待値テーブルデータ
     * @param ignoreCols 一括比較対象外カラム
     * @throws Exception
     */
    private static void assertDbEqualsCsv(final ITable expectedTable,
            final Map<String, String[]> ignoreColsMap) throws Exception {

        final String tableName = expectedTable.getTableMetaData()
                .getTableName();
        String[] ignoreCols = null;
        if (ignoreColsMap != null) {
            ignoreCols = ignoreColsMap.get(expectedTable.getTableMetaData()
                    .getTableName());
        }

        // NULL値設定
        ReplacementTable replacedTable = new ReplacementTable(expectedTable);
        for (String nullLabel : NULL_DATA_LABELS) {
            replacedTable.addReplacementObject(nullLabel, null);
        }

        IDatabaseConnection connection = null;
        try {
            // DBのデータを取得
            connection = TesterConfig.getInstance().getTestConnection();
            final IDataSet databaseDataSet = connection.createDataSet();
            final ITable actualTable = databaseDataSet.getTable(tableName);

            // 行数比較
            final int size = actualTable.getRowCount();
            if (size != replacedTable.getRowCount()) {
                throw new ComparisonFailure("row count (table=" + tableName
                        + ")", String.valueOf(replacedTable.getRowCount()),
                        String.valueOf(size));
            }

            // 比較する
            if (ignoreCols == null) {
                Assertion.assertEquals(replacedTable, actualTable);
            } else {
                Assertion.assertEqualsIgnoreCols(replacedTable, actualTable,
                        ignoreCols);
            }

        } catch (final Exception e) {
            throw new RuntimeException(e);

        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (final SQLException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    /**
     * API呼び出し履歴の登録内容をチェックする。
     *
     * <pre>
     * 日時カラムは現在日時誤差チェック。
     * レスポンス文字列とレスポンスカラム内容をチェック。
     * その他はcsvと比較。
     * </pre>
     *
     * @param res 比較対象のレスポンス情報
     * @throws Exception
     */
    public void assertCallHistEquals(String res, String assertDataPath)
            throws Exception {
        String tablename = "wallet_api_call_hist_tbl";
        if (Files.exists(Paths.get(assertDataPath))) {
            // System.out.println("DBチェック(API呼び出し履歴)：" + testData);
            // 比較時、無視するカラム一覧
            String[] ignoreColumns = { "EXECUTE_DATE", "RESPONSE",
                    "REGISTER_DATE", "MODIFY_DATE" };

            // 期待DBチェック
            assertDbEqualsCsv(assertDataPath, tablename, ignoreColumns);

            assertColumnEquals(new String[] { res }, tablename, "RESPONSE");
            assertColumnEqualsNow(tablename, "EXECUTE_DATE");
            assertColumnEqualsNow(tablename, "REGISTER_DATE");
            assertColumnEqualsNow(tablename, "MODIFY_DATE");
        }
    }


    /**
     * API呼び出し履歴のレスポンス内容をチェックする。
     *
     * @param expectedXmlFilePath マスク処理後レスポンスXML
     */
    public void assertCallHistMskEquals(String expectedXmlFilePath) {

    	IDatabaseConnection connection = null;
        String tablename = "wallet_api_call_hist_tbl";

        File file = new File(expectedXmlFilePath);
        FileReader filereader;

		// DBのデータを取得
        connection = TesterConfig.getInstance().getTestConnection();
        IDataSet databaseDataSet;
		try {
			filereader = new FileReader(file);
			databaseDataSet = connection.createDataSet();
	        ITable actualTable = databaseDataSet.getTable(tablename);
	        Object res = actualTable.getValue(0, "RESPONSE");
	        // 類似性のチェック
	        XMLUnit.setIgnoreWhitespace(true); // スペースの比較は無視
	        XMLUnit.setIgnoreComments(false); // コメントは比較対象とする。期待XMLにはコメントは記載しない。
	        XMLAssert.assertXMLEqual(filereader, new StringReader(res.toString()));

	        assertColumnEqualsNow(tablename, "EXECUTE_DATE");
	        assertColumnEqualsNow(tablename, "REGISTER_DATE");
	        assertColumnEqualsNow(tablename, "MODIFY_DATE");

		} catch (SQLException e) {
		} catch (DataSetException e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		} catch (SAXException e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		} catch (IOException e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		}
	}

    /**
     * XMLを比較する。<br>
     * スペース、改行の相違は無視する。<br>
     * タグの順番は比較する。<br>
     * コメントは比較する。期待XMLにコメントは記載しないこと。つまり結果にコメントが含まれたらエラーと判断したい。
     *
     * @param expectedXmlFilePath 期待XMLのファイルパス
     * @param actualXml 比較対象のXML文字列
     */
    protected static void assertXmlEquals(String expectedXmlFilePath,
            String actualXml) {

        File file = new File(expectedXmlFilePath);
        FileReader filereader;
        try {
            filereader = new FileReader(file);
            // 類似性のチェック
            XMLUnit.setIgnoreWhitespace(true); // スペースの比較は無視
            XMLUnit.setIgnoreComments(false); // コメントは比較対象とする。期待XMLにはコメントは記載しない。
            XMLAssert.assertXMLEqual(filereader, new StringReader(actualXml));

        } catch (FileNotFoundException e) {
            e.printStackTrace();
            fail();
        } catch (SAXException e) {
            e.printStackTrace();
            fail();
        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }

    }

    /**
     * XMLを比較する。<br>
     * スペース、改行の相違は無視する。<br>
     * タグの順番は比較する。<br>
     * コメントは比較する。期待XMLにコメントは記載しないこと。つまり結果にコメントが含まれたらエラーと判断したい。
     *
     * @param expectedXmlFilePath 期待XMLのファイルパス
     * @param actualXml 比較対象のXML文字列
     */
    protected static void assertXmlEqualsIgnoreValue(
            String expectedXmlFilePath, String actualXml) {

        File file = new File(expectedXmlFilePath);
        FileReader filereader;
        try {
            filereader = new FileReader(file);
            // 類似性のチェック
            XMLUnit.setIgnoreWhitespace(true); // スペースの比較は無視
            XMLUnit.setIgnoreComments(false); // コメントは比較対象とする。期待XMLにはコメントは記載しない。

            DetailedDiff dd = new DetailedDiff(new Diff(filereader,
                    new StringReader(actualXml)));
            List l = dd.getAllDifferences();

            for (Iterator i = l.iterator(); i.hasNext();) {
                Difference d = (Difference) i.next();
                d.getDescription();
                if (!IGNORE_XML_VALUE.equals(d.getControlNodeDetail()
                        .getValue())) {
                    fail(d.toString());
                }
                System.out.println(d);
                // ログへ出力
                writeLog(d.toString());
            }

        } catch (FileNotFoundException e) {
            e.printStackTrace();
            fail();
        } catch (SAXException e) {
            e.printStackTrace();
            fail();
        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }

    }

    /**
     * 現在時刻(yyyyMMddHHmmss)と比較
     *
     * @param targetTime yyyyMMddHHmmss
     * @return
     */
    public static boolean checkNow(long targetTime) {
        SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMddHHmmss");
        String nowStr = sdf.format(new Date());
        long nowMax = Long.parseLong(nowStr) + 1;
        long nowMin = Long.parseLong(nowStr) - 1;
        return nowMax >= targetTime && targetTime >= nowMin;
    }

    /**
     * 現在時刻(yyyyMMddHHmmss)と比較する
     *
     * @param now yyyyMMddHHmmss
     * @param target yyyyMMddHHmmss
     * @param margin 許容誤差
     */
    public static boolean checkNow(long target, long margin) {
        long now = (new Date()).getTime();
        long nowMax = now + margin;
        long nowMin = now - margin;
        return nowMin <= target && target <= nowMax;
    }

    /**
     * テストケースごとのテーブル初期化用のデータが入っているディレクトリ名を返す。
     * 返す値は、テストケースのメソッド名の先頭の「_」を「-」に置換したもの。
     * ※テストケースごとの初期化用データのディレクトリ名をメソッド名と同名にすると、
     * Eclipse上でパッケージとみなされプロジェクトエクスプローラー等でみずらくなってしまうため、 先頭の「_」を「-」にしている。
     *
     * @return テーブル初期化用のデータが入っているディレクトリ名
     */
    protected String getTestDataDirName() {
        String methodName = Thread.currentThread().getStackTrace()[2]
                .getMethodName();

        methodName = methodName.replaceFirst("_", "-");
        return methodName;

    }

    /**
     * テストケースごとのテーブル初期化用のデータが入っているディレクトリ名を返す。 このクラス内でのみ使用する。
     */
    protected String getTestDataFullPathForBaseLogic() {

        // c:\ から プロジェクトまでのパス
        String projectPath = System.getProperty("user.dir");

        StackTraceElement stackTraceElement = Thread.currentThread()
                .getStackTrace()[4];

        // パッケージ部分
        String className = stackTraceElement.getClassName();
        className = className.substring(0, className.lastIndexOf("."));
        String packagePath = className.replaceAll("\\.", "/");

        // メソッド名部分
        String methodName = stackTraceElement.getMethodName();
        methodName = methodName.replaceFirst("_", "-");

        String fullPath = projectPath + "/src/test/java/" + packagePath + "/"
                + methodName;

        return fullPath;

    }

    /**
     * テストメソッド名を出力する。 実際は呼び出し元のメソッド名を出力する。
     */
    protected void printMethodName() {

        // メソッド名取得
        String methodName = Thread.currentThread().getStackTrace()[2]
                .getMethodName();

        // コンソールへ出力
        System.out
                .println("--------------------------------------------------------------------------------");
        System.out.println("テストメソッド名:" + methodName);
        System.out
                .println("--------------------------------------------------------------------------------");

        // ログへ出力
        writeLog("--------------------------------------------------------------------------------");
        writeLog("テストメソッド名:" + methodName);
        writeLog("--------------------------------------------------------------------------------");

    }

    abstract protected String getParamDataXlsFilePath();

    // ================================================================================================================
    // ■ログ検証
    // ================================================================================================================
    /**
     * ログ検証開始を設定します。
     *
     * <pre>
     * 本メソッドが呼び出された時点以降のログのみを検証対象とします。
     * 呼び出しがない場合、ログファイルの先頭から検証を行います。
     * </pre>
     */
    protected void startLogCheck() {
        // 合致ログ行データクリア
        assertLines.clear();

        try {
        	String base = TesterConfig.getInstance().getTestBasePath();
        	// ホスト名アドレスを取得
        	String hostName = InetAddress.getLocalHost().getHostName();
            this.logFile = Paths.get(base + "/data/mizuho/logs/MIZUHO_"+hostName + "_WA00.log");

            // 現在行取得
            startLine = Files.lines(logFile).count();
        } catch (final IOException e) {
            startLine = 0;
        }
    }

    /**
     * エラーログ（WARN）が出力されていることの検証
     *
     * @param expectedMessage
     * @throws IOException
     */
    protected void assertWarnLogPresent(final String expectedMessage) throws IOException {
        assertLogPresent(true, "\tERROR\t", expectedMessage);
    }

    /**
     * エラーログ（ERROR）が出力されていることの検証
     *
     * @param expectedMessage
     * @throws IOException
     */
    protected void assertErrorLogPresent(final String expectedMessage) throws IOException {
        assertLogPresent(true, "\tFATAL\t", expectedMessage);
    }

    /**
     * ログ検証（期待されるログが出力されていることを検証）
     *
     * @param isSameLine すべての対象文字列が同一行に出力されていることを要する場合はtrue
     * @param expectedMessages 対象文字列
     * @throws IOException
     */
    protected void assertLogPresent(final boolean isSameLine, final String... expectedMessages) throws IOException {

        String params = "[\"" + StringUtils.join(expectedMessages, "\",\"") + "\"]";

       if ((isSameLine && !isMessagesPresentAtSameLine(expectedMessages))) {
         // ログ結果が不一致のためであるためエラーとする。
    	   loggingProcessResult("NG:エラーメッセージ( " + params+")");
    	   throw new AssertionError("【NG】エラーメッセージ： " + params);
        }
       writeLog("--- エラーログ 確認結果 @【OK】");
    }
    /**
     * ログ（同一行）に対象文字列がすべて出力されているか
     *
     * @param expectedMessage
     * @return true：出力がある場合 / false：出力がない場合
     * @throws IOException
     */
    public boolean isMessagesPresentAtSameLine(final String... expectedMessages) throws IOException {

    	String base = TesterConfig.getInstance().getTestBasePath();
    	// ホスト名アドレスを取得
    	String hostName = InetAddress.getLocalHost().getHostName();
        this.logFile = Paths.get(base + "/data/mizuho/logs/MIZUHO_"+hostName + "_WA00.log");
        if (ArrayUtils.isEmpty(expectedMessages)) {
            throw new RuntimeException("ログ検証対象文字列未指定");
        }

        try (Stream<String> lines = Files.lines(logFile, StandardCharsets.UTF_8).skip(startLine)) {
            for (String line : (Iterable<String>) lines::iterator) {
                // 同じ行にすべての対象文字列が出力されているかチェック
                if (isContainsAll(line, expectedMessages)) {
                    // 含まれている場合、合致行データに追加
                    assertLines.add(line);
                    return true;
                }
            }
        }
        return false;
    }

    /**
     * 検索文字がすべて含まれているか
     *
     * @param line
     * @param searchChars
     * @return
     */
    private boolean isContainsAll(final String line, final String... searchChars) {
        for (String searchText : searchChars) {
            if (!StringUtils.contains(line, searchText)) {
                return false;
            }
        }
        return true;
    }


    /**
     * ログ出力
     * @param text
     */
    protected static void writeLog(String text){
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

        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    /**
     * 検証処理単位での結果ログを出力します。
     *
     * @param processMessage 検証処理内容として出力する文字列
     * @param result 結果として出力する文字列
     */
    protected void loggingProcessResult(final String result) {

        String logHeader = "--- 実行結果 @" + "【" + result + "】";
        // テストログ
        writeLog(logHeader);
    }

 // ================================================================================================================
 // ■ スタブ
 // ================================================================================================================
    /**
     * みずほダイレクト スタブ テスト用ファイルで置き換え
     */
    public static void copyDirectStubToken(String path) {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_DIRECT);

        copyDirectStub(path, stubRoot, true);
    }

    /**
     * みずほダイレクト スタブ テスト用ファイルで置き換え
     */
    public static void copyDirectStub(String path) {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_DIRECT_GET);

        copyDirectStub(path, stubRoot, true);
    }

    /**
     * みずほダイレクト スタブ コピー
     */
    private static void copyDirectStub(String sourceRoot, String targetRoot,
            boolean isBackUp) {

        FileSystem fs = FileSystems.getDefault();
        String filename = null;

        try {
            File dir = new File(sourceRoot);
            for (File file : dir.listFiles()) {
                filename = file.getName();
                if (-1 < Arrays.binarySearch(MIZUHO_DIRECT_STUB, filename)) {

                    Path source = fs.getPath(sourceRoot, filename);
                    Path target = fs.getPath(targetRoot, filename);

                    // バックアップ作成
                    if (isBackUp) {
                        Path targetbk = fs
                                .getPath(targetRoot, filename + ".bk");
                        Files.copy(target, targetbk);
                    }

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * みずほダイレクト スタブ テスト用をオリジナルに戻す
     */
    public static void restoreDirectStub() {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_DIRECT);

        String stubGetRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_DIRECT_GET);

        FileSystem fs = FileSystems.getDefault();

        String filenameBk = null;
        String filename = null;

        try {

            File dir = new File(stubRoot);

            for (File file : dir.listFiles()) {

                filenameBk = file.getName();
                filename = filenameBk.replaceAll("\\.bk$", "");

                if (filenameBk.endsWith(".bk")
                        && -1 < Arrays.binarySearch(MIZUHO_DIRECT_STUB, filename)) {

                    Path source = fs.getPath(stubRoot, filenameBk);
                    Path target = fs.getPath(stubRoot, filename);

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);

                    Files.delete(source);
                }
            }

            File dirGet = new File(stubGetRoot);

            for (File file : dirGet.listFiles()) {

                filenameBk = file.getName();
                filename = filenameBk.replaceAll("\\.bk$", "");

                if (filenameBk.endsWith(".bk")
                        && -1 < Arrays.binarySearch(MIZUHO_DIRECT_STUB, filename)) {

                    Path source = fs.getPath(stubGetRoot, filenameBk);
                    Path target = fs.getPath(stubGetRoot, filename);

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);

                    Files.delete(source);
                }
            }

        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * JOC スタブ テスト用ファイルで置き換え
     */
    public static void copyJocStub(String path) {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_JOC);

        copyJocStub(path, stubRoot, true);
    }

    /**
     * JOC スタブ コピー
     */
    private static void copyJocStub(String sourceRoot, String targetRoot,
            boolean isBackUp) {

        FileSystem fs = FileSystems.getDefault();
        String filename = null;

        try {
            File dir = new File(sourceRoot);
            for (File file : dir.listFiles()) {
                filename = file.getName();
                if (-1 < Arrays.binarySearch(MY_JCB_STUB, filename)) {

                    Path source = fs.getPath(sourceRoot, filename);
                    Path target = fs.getPath(targetRoot, filename);

                    // バックアップ作成
                    if (isBackUp) {
                        Path targetbk = fs
                                .getPath(targetRoot, filename + ".bk");
                        Files.copy(target, targetbk);
                    }

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * JOC スタブ テスト用をオリジナルに戻す
     */
    public static void restoreJocStub() {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_JOC);

        FileSystem fs = FileSystems.getDefault();

        String filenameBk = null;
        String filename = null;

        try {

            File dir = new File(stubRoot);

            for (File file : dir.listFiles()) {

                filenameBk = file.getName();
                filename = filenameBk.replaceAll("\\.bk$", "");

                if (filenameBk.endsWith(".bk")
                        && -1 < Arrays.binarySearch(MY_JCB_STUB, filename)) {

                    Path source = fs.getPath(stubRoot, filenameBk);
                    Path target = fs.getPath(stubRoot, filename);

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);

                    Files.delete(source);
                }
            }

        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * TSM スタブ テスト用ファイルで置き換え
     */
    public static void copyTsmStub(String path) {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_TSM);

        copyTsmStub(path, stubRoot, true);
    }

    /**
     * みずほダイレクト スタブ コピー
     */
    private static void copyTsmStub(String sourceRoot, String targetRoot,
            boolean isBackUp) {

        FileSystem fs = FileSystems.getDefault();
        String filename = null;

        try {
            File dir = new File(sourceRoot);
            for (File file : dir.listFiles()) {
                filename = file.getName();
                if (-1 < Arrays.binarySearch(TSM_STUB, filename)) {

                    Path source = fs.getPath(sourceRoot, filename);
                    Path target = fs.getPath(targetRoot, filename);

                    // バックアップ作成
                    if (isBackUp) {
                        Path targetbk = fs
                                .getPath(targetRoot, filename + ".bk");
                        Files.copy(target, targetbk);
                    }

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }

    /**
     * みずほダイレクト スタブ テスト用をオリジナルに戻す
     */
    public static void restoreTsmStub() {

        String stubRoot = TesterConfig.getInstance().getProperty(
                ApplicationProperties.APP_STUB_TSM);

        FileSystem fs = FileSystems.getDefault();

        String filenameBk = null;
        String filename = null;

        try {

            File dir = new File(stubRoot);

            for (File file : dir.listFiles()) {

                filenameBk = file.getName();
                filename = filenameBk.replaceAll("\\.bk$", "");

                if (filenameBk.endsWith(".bk")
                        && -1 < Arrays.binarySearch(TSM_STUB, filename)) {

                    Path source = fs.getPath(stubRoot, filenameBk);
                    Path target = fs.getPath(stubRoot, filename);

                    Files.copy(source, target,
                            StandardCopyOption.REPLACE_EXISTING);

                    Files.delete(source);
                }
            }


        } catch (IOException e) {
            e.printStackTrace();
            fail();
        }
    }
}
package jp.co.dnp.wallet.api.service.virtualdebit.logic;

import java.sql.Timestamp;
import java.util.HashMap;
import java.util.List;
import java.util.StringJoiner;

import org.hibernate.HibernateException;

import jp.co.dnp.wallet.api.base.code.BaseMessageCode;
import jp.co.dnp.wallet.api.base.code.PlaceHolder;
import jp.co.dnp.wallet.api.base.logic.resparam.BaseApiLogicRes;
import jp.co.dnp.wallet.api.core.code.EncryptionActionType;
import jp.co.dnp.wallet.api.core.code.EncryptionResult;
import jp.co.dnp.wallet.api.core.code.GetServiceAccessTokenSeedIdResult;
import jp.co.dnp.wallet.api.core.code.LinkLiftFlag;
import jp.co.dnp.wallet.api.core.code.MessageCode;
import jp.co.dnp.wallet.api.core.code.PlaceHolderCore;
import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.code.TableUpdateKind;
import jp.co.dnp.wallet.api.core.code.ValidatorResult;
import jp.co.dnp.wallet.api.core.domain.dao.UserAccountLinkDao;
import jp.co.dnp.wallet.api.core.domain.dao.UserServiceDao;
import jp.co.dnp.wallet.api.core.domain.dao.UserServiceLinkDao;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.domain.database.IHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateTransaction;
import jp.co.dnp.wallet.api.core.domain.entity.UserAccountLinkEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserAccountLinkPrimaryKeys;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceLinkEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceLinkPrimaryKeys;
import jp.co.dnp.wallet.api.core.domain.entity.UserServicePrimaryKeys;
import jp.co.dnp.wallet.api.core.dto.ApiError;
import jp.co.dnp.wallet.api.core.dto.WalletUserInfoDto;
import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.core.lang.DataException;
import jp.co.dnp.wallet.api.core.lang.DnpApiLogicException;
import jp.co.dnp.wallet.api.core.lang.FatalException;
import jp.co.dnp.wallet.api.core.lang.UtilityException;
import jp.co.dnp.wallet.api.core.logic.ILogicRes;
import jp.co.dnp.wallet.api.core.logic.resparam.xmlentity.ResultXmlEntity;
import jp.co.dnp.wallet.api.core.utility.DateUtility;
import jp.co.dnp.wallet.api.core.utility.WalletApiCoreUtility;
import jp.co.dnp.wallet.api.core.utility.logger.ApplicationLogger;
import jp.co.dnp.wallet.api.mizuho.core.code.AccountType;
import jp.co.dnp.wallet.api.mizuho.core.code.ServiceId;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31701UserTransmissionDataDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801ExternalSystemDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801UserDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801UserModifyHistDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801UserModifyHistDetailDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31701UserTransmissionDataEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801ExternalSystemEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801UserEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801UserModifyHistDetailEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801UserModifyHistDetailPrimaryKeys;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801UserModifyHistEntity;
import jp.co.dnp.wallet.api.mizuho.service.core.logic.BaseServiceLogic;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.GetIdResult;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiConnectConstant;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiId;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitIndexIdCode;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitMessageCode;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitPlaceHolder;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitRequestScope;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.utility.VirtualDebitApiUtility;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam.LinkUseInfoLogicReq;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.LinkUseInfoLogicRes;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.LinkUseInfoLogicResXmlEntity;;

/**
 * サービス登録ロジッククラス<br>
 */
public class LinkUseInfoLogic extends BaseServiceLogic {

    /** エラーコード 515 */
    private static final String ERR_CODE_515 = VirtualdebitApiId.API_ID_31801101
            .getId() + ProcResult.RESULT_CODE_515.getCode();

    /** エラーコード 701 */
    private static final String ERR_CODE_701 = VirtualdebitApiId.API_ID_31801101
            .getId() + ProcResult.RESULT_CODE_701.getCode();

    /** エラーコード 811 */
    private static final String ERR_CODE_811 = VirtualdebitApiId.API_ID_31801101
            .getId() + ProcResult.RESULT_CODE_811.getCode();

    /** エラーコード 901 */
    private static final String ERR_CODE_901 = VirtualdebitApiId.API_ID_31801101
            .getId() + ProcResult.ERROR.getCode();

    /**
     * 業務エラー：口座番号不一致
     */
    private static final String ERR_CODE_51501 = ERR_CODE_515 + "01";

    /**
     * 業務エラー：ウォレット会員不存在
     */
    private static final String ERR_CODE_70102 = ERR_CODE_701 + "02";

    /**
     * 業務エラー：退会者エラー
     */
    private static final String ERR_CODE_70104 = ERR_CODE_701 + "04";
    /**
     * 業務エラー：利用停止エラー
     */
    private static final String ERR_CODE_70106 = ERR_CODE_701 + "06";

    /**
     * データエラー：会員情報存在エラー
     */
    private static final String ERR_CODE_90107 = ERR_CODE_901 + "07";

    /**
     * データエラー：会員引継電文情報取得存在エラー
     */
    private static final String ERR_CODE_90108 = ERR_CODE_901 + "08";

    /**
     * データエラー：暗号化鍵情報取得エラー（口座番号(10桁)）
     */
    private static final String ERR_CODE_90109 = ERR_CODE_901 + "09";

    /**
     * データエラー：暗号化失敗（口座番号(10桁)）
     */
    private static final String ERR_CODE_90110 = ERR_CODE_901 + "10";

    /**
     * データエラー：外部システム情報取得件数
     */
    private static final String ERR_CODE_90111 = ERR_CODE_901 + "11";

    /**
     * データエラー：採番情報取得エラー
     */
    private static final String ERR_CODE_90113 = ERR_CODE_901 + "13";

    /**
     * データエラー：外部サービス会員情報不存在エラー
     */
    private static final String ERR_CODE_90114 = ERR_CODE_901 + "14";

    /**
     * データエラー：変更履歴ID採番情報取得エラー
     */
    private static final String ERR_CODE_90115 = ERR_CODE_901 + "15";

    /**
     * 業務エラー：利用サービス情報（オートデビット口座サービス）存在なし
     */
    private static final String ERR_CODE_81101 = ERR_CODE_811 + "01";

    /**
     * 区切り文字
     */
    private static final String COMMA = "、";

    /**
     * マスク文字列
     */
    private static final String MASK = "************";

    /**
     * {@inheritDoc}
     */
    protected final void initProc() {
        iLogicRes = new LinkUseInfoLogicRes();
        setEntity(new LinkUseInfoLogicResXmlEntity());
        setLogger(new ApplicationLogger(this.getClass().getName()));
    }

    @Override
    protected final String getApiId() {
        return VirtualdebitApiId.API_ID_31801101.getId();
    }

    @Override
    protected final String getSepId() {
        return VirtualdebitApiId.API_ID_31801101.getSepId();
    }

    @Override
    protected final ILogicRes executeMainLogic() throws ApiException {

        BaseApiLogicRes apiRes = (BaseApiLogicRes) getILogicRes();

        // [内部I/F 2]外部サービスアクティブ判定
        judgeExternalServiceUse(ServiceId.SERVICE_ID_31801.getId());

        PublicHibernateTransaction tran = null;
        PublicHibernateConnection connectionPB = null;

        try {
            // [処理 1]全体スコープのトランザクション開始
            // 全体スコープのコネクションのトランザクションが開始されてなければ開始する。
            tran = (PublicHibernateTransaction) PublicHibernateTransaction
                    .getTransaction();
            tran.beginTransaction();
            connectionPB = (PublicHibernateConnection) HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PUBLIC);

            // [DB取得 1]ウォレット会員情報取得（レコードロック）
            WalletUserInfoDto walletUserInfoDto = getWalletUserInfoDto(
                    getAccessTokenInfoEntity().getUserId(), ERR_CODE_70102,
                    connectionPB);

            // [内部I/F 3]会員状態チェック
            checkUserState(walletUserInfoDto.getUserInfoEntity(),
                    ERR_CODE_70104, ERR_CODE_70106, ERR_CODE_90107);

            // [DB取得 2]会員-サービス紐付け情報(オートデビット口座)取得
            checkServiceInfoAccount(connectionPB);

            // [DB取得 3]会員引継電文情報取得
            Service31701UserTransmissionDataEntity service31701UserTransmissionDataEntity = getUserTransmissionData(
                    connectionPB);

            // [内部I/F 4]暗号化処理
            LinkUseInfoLogicReq req = (LinkUseInfoLogicReq) getInparam();
            String encAccountNumber = encryptStr(req.getAccountNo(),
                    ERR_CODE_90109, ERR_CODE_90110,
                    VirtualdebitPlaceHolder.PH_ACCOUNT);

            // [処理 2]支店コード/口座番号/預金種目チェック
            checkUserTransmissionData(req.getBranchNo(), encAccountNumber,
                    req.getAccountType(),
                    service31701UserTransmissionDataEntity);

            // [DB取得 5]外部システム情報取得
            HashMap<String, String> serviceExternalSystemMap = getServiceExternalSystem(
                    connectionPB);

            // [内部I/F 6]口座番号のマスク処理
            String maskAccountNumber = WalletApiCoreUtility.maskString(
                    req.getAccountNo(),
                    serviceExternalSystemMap
                            .get(VirtualdebitApiConnectConstant.ACCOUNT_NUMBER_MASK_BIT
                                    .getConstant()));
            // [内部I/F 7]申込書イメージ番号のマスク処理
            String maskImageNo = WalletApiCoreUtility.maskString(
                    req.getImageNo(),
                    serviceExternalSystemMap
                            .get(VirtualdebitApiConnectConstant.IMAGE_NUMBER_MASK_BIT
                                    .getConstant()));

            // [処理 3]外部サービス会員情報（表示用）文字列の形成
            String displayServiceStr = getDisplayServiceStr(req,
                    maskAccountNumber, maskImageNo);

            // [DB取得 4]会員-サービス紐付け情報(オートデビットカード)取得（レコードロック）
            UserServiceLinkEntity userServiceLinkEntity = getServiceInfoVirtualDebit(
                    connectionPB);

            String externalServiceUserId = "";
            String existDisplayServiceUserId = " ";// 半角スペース

            // [DB取得 4]の結果
            if (userServiceLinkEntity == null) {
                // [内部I/F 5]サービスアクセストークン生成
                externalServiceUserId = getServiceAccessToken(
                        ServiceId.SERVICE_ID_31801.getId());
                // [DB出力 1]会員-サービス紐付け情報（オートデビットカード）登録
                insertUserServiceLink(connectionPB);

                // [DB出力 2]外部サービス会員情報（オートデビットカード）登録
                insertUserService(connectionPB, externalServiceUserId,
                        displayServiceStr);

            } else {
                // [DB出力 3]会員-サービス紐付け情報（オートデビットカード）更新
                updateUserServiceLink(connectionPB, userServiceLinkEntity);

                // [DB取得 6]外部サービス会員情報（オートデビットカード）取得
                UserServiceEntity userServiceEntity = getUserService(
                        connectionPB);

                externalServiceUserId = userServiceEntity.getPrimaryKeys()
                        .getExternalServiceUserId();

                existDisplayServiceUserId = userServiceEntity
                        .getDisplayServiceUserId();

                // [DB出力 4]外部サービス会員情報（オートデビットカード）更新
                updateUserService(connectionPB, userServiceEntity,
                        displayServiceStr);

            }

            // [DB出力 5]会員－口座紐付け情報（オートデビットカード） 登録
            insertUserAccountLink(connectionPB, req, encAccountNumber);

            // [DB出力 6]サービス別会員情報（オートデビットカード）登録
            insertService31801User(connectionPB, req, externalServiceUserId,
                    encAccountNumber);

            // [処理 4]全体スコープをコミット
            tran.commit();
            tran = null;

            // 変更履歴、変更履歴詳細登録
            insertModify(externalServiceUserId, existDisplayServiceUserId,
                    displayServiceStr);

        } finally {
            // ロールバック
            if (tran != null) {
                tran.rollback();
            }
        }

        // 取得した内容をまとめて戻す
        // 返却値を設定
        LinkUseInfoLogicResXmlEntity resEntity = createResponceXmlEntity();
        apiRes.setEntity(resEntity);

        return apiRes;
    }

    @Override
    protected final String getRequestScope() {
        return VirtualdebitRequestScope.DebitFunction.getCode();
    }

    /**
     * 会員-サービス紐付け情報（オートデビット口座）取得
     *
     * @param connection コネクション
     * @throws ApiException API例外
     */
    private void checkServiceInfoAccount(final IHibernateConnection connection)
            throws ApiException {
        // 会員-サービス紐付け情報（オートデビットカード）取得
        UserServiceLinkDao userServiceLinkDao = new UserServiceLinkDao(
                connection);
        UserServiceLinkEntity userServiceLinkEntity = userServiceLinkDao
                .getLinkUserServiceInfo(getAccessTokenInfoEntity().getUserId(),
                        ServiceId.SERVICE_ID_31701.getId(),
                        LinkLiftFlag.LINK.getCode());

        // 会員-サービス紐付け情報（オートデビット口座）取得件数が0件の場合
        if (userServiceLinkEntity == null) {
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_701.getCode(),
                    new ApiError(ERR_CODE_81101,
                            MessageCode.E_00000_001_009.getCode(),
                            new Object[] { PlaceHolderCore.PH_USER_ID,
                                    ServiceId.SERVICE_ID_31701.getId() },
                            ValidatorResult.TYPE_ERROR));
        }
    }

    /**
     * 会員引継電文情報取得
     *
     * @param connection コネクション
     * @return Service31701UserTransmissionDataEntity
     * @throws ApiException API例外
     */
    private Service31701UserTransmissionDataEntity getUserTransmissionData(
            final IHibernateConnection connection) throws ApiException {

        // 会員引継電文情報取得
        Service31701UserTransmissionDataDao dao = new Service31701UserTransmissionDataDao(
                connection);
        List<Service31701UserTransmissionDataEntity> list = dao
                .getUserTransmissionDataByUserId(
                        getAccessTokenInfoEntity().getUserId(),
                        ServiceId.SERVICE_ID_31701.getId());

        // 会員引継電文情報取得件数が1件以外の場合
        if (list.size() != 1) {
            // データエラー
            throw new DataException(new ApiError(ERR_CODE_90108,
                    BaseMessageCode.E_10000_000_016.getCode(), new Object[] {
                            VirtualdebitPlaceHolder.USER_TRANSMISSION_DATA }));

        }
        return list.get(0);
    }

    /**
     * 外部システム情報の取得
     *
     * @param connection コネクション
     * @return 外部システム情報
     * @throws DataException データエラー
     */
    private HashMap<String, String> getServiceExternalSystem(
            final IHibernateConnection connection) throws DataException {

        String[] params = new String[] {
                VirtualdebitApiConnectConstant.ACCOUNT_NUMBER_MASK_BIT
                        .getConstant(),
                VirtualdebitApiConnectConstant.IMAGE_NUMBER_MASK_BIT
                        .getConstant() };

        Service31801ExternalSystemDao dao = new Service31801ExternalSystemDao(
                connection);
        List<Service31801ExternalSystemEntity> list = dao.findParameter(params);

        if ((list == null) || (list.size() != params.length)) {
            // データエラー
            throw new DataException(new ApiError(ERR_CODE_90111,
                    MessageCode.E_00000_001_008.getCode()));
        }

        HashMap<String, String> map = new HashMap<String, String>();
        // データ取得出来た場合はDBの値を設定する
        for (Service31801ExternalSystemEntity entity : list) {
            map.put(entity.getParameter(), entity.getSettingInfo());
        }

        return map;
    }

    /**
     * 会員-サービス紐付け情報(オートデビットカード)取得（レコードロック）
     *
     * @param connection コネクション
     * @return UserServiceLinkEntityエンティティ
     * @throws ApiException API例外
     */
    private UserServiceLinkEntity getServiceInfoVirtualDebit(
            final IHibernateConnection connection) throws ApiException {
        // 会員-サービス紐付け情報（オートデビットカード）取得
        UserServiceLinkDao userServiceLinkDao = new UserServiceLinkDao(
                connection);
        UserServiceLinkEntity userServiceLinkEntity = userServiceLinkDao
                .getLinkUserServiceInfoAndLock(
                        getAccessTokenInfoEntity().getUserId(),
                        ServiceId.SERVICE_ID_31801.getId());

        return userServiceLinkEntity;
    }

    /**
     * サービスアクセストークンの生成
     *
     * @param serviceId サービスID
     * @return サービスアクセストークン
     * @throws DataException 採番情報取得エラー
     */
    private String getServiceAccessToken(final String serviceId)
            throws DataException {

        String seedId;
        try {
            seedId = WalletApiCoreUtility
                    .getServiceAccessTokenSeedId(serviceId);

        } catch (UtilityException e) {

            if (e.getUtilResponseCode() == GetServiceAccessTokenSeedIdResult.NUMBERING_ERROR
                    .getCode()) {
                // 採番情報取得エラー
                throw new DataException(
                        new ApiError(ERR_CODE_90113,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] {
                                        PlaceHolder.PH_SERVICE_ACCESS_TOKEN }),
                        e);

            } else {
                throw new FatalException(e);
            }
        }

        // 採番ID
        return seedId;
    }

    /**
     * 会員-サービス紐付け情報（オートデビットカード） 登録
     *
     * @param connection コネクション
     */
    private void insertUserServiceLink(final IHibernateConnection connection) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        UserServiceLinkDao dao = new UserServiceLinkDao(connection);
        UserServiceLinkEntity entity = new UserServiceLinkEntity();

        UserServiceLinkPrimaryKeys primaryKeys = new UserServiceLinkPrimaryKeys();
        primaryKeys.setUserId(getAccessTokenInfoEntity().getUserId());
        primaryKeys.setExternalServiceId(ServiceId.SERVICE_ID_31801.getId());
        entity.setPrimaryKeys(primaryKeys);
        entity.setLinkLiftFlag(LinkLiftFlag.LINK.getCode());

        entity.setRegisterDate(nowDate);
        entity.setRegisterId(getAccessTokenInfoEntity().getUserId());
        entity.setRegisterKind(TableUpdateKind.PERSON.getCode());

        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        dao.register(entity);
    }

    /**
     * 会員-サービス紐付け登録テーブルの更新
     *
     * @param connection コネクション
     * @param userServiceLinkEntity UserServiceLinkEntity
     */
    private void updateUserServiceLink(final IHibernateConnection connection,
            final UserServiceLinkEntity entity) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        entity.setLinkLiftFlag(LinkLiftFlag.LINK.getCode());
        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        new UserServiceLinkDao(connection).update(entity);
    }

    /**
     * 外部サービス会員情報（オートデビットカード）取得
     *
     * @param connection コネクション
     * @return userServiceEntity UserServiceEntity
     * @throws ApiException API例外
     */
    private UserServiceEntity getUserService(
            final IHibernateConnection connection) throws ApiException {
        // 会員-サービス紐付け情報（オートデビットカード）取得
        UserServiceDao userServiceDao = new UserServiceDao(connection);
        List<UserServiceEntity> list = userServiceDao.getUserServiceByUserId(
                getAccessTokenInfoEntity().getUserId(),
                ServiceId.SERVICE_ID_31801.getId());

        if (list.size() != 1) {
            // データエラー
            throw new DataException(new ApiError(ERR_CODE_90114,
                    BaseMessageCode.E_10000_000_016.getCode(),
                    new Object[] { PlaceHolderCore.PH_USER_SERVICE }));
        }

        return list.get(0); // 先頭1件を返却
    }

    /**
     * 外部サービス会員情報（オートデビットカード） 登録
     *
     * @param connection コネクション
     * @param serviceAccessToken サービスアクセストークン
     * @param displayServiceUserId 外部サービス会員情報(表示用)
     */
    private void insertUserService(final IHibernateConnection connection,
            final String serviceAccessToken,
            final String displayServiceUserId) {

        UserServiceDao dao = new UserServiceDao(connection);
        UserServiceEntity entity = new UserServiceEntity();

        UserServicePrimaryKeys primaryKeys = new UserServicePrimaryKeys();

        primaryKeys.setUserId(getAccessTokenInfoEntity().getUserId());
        primaryKeys.setExternalServiceId(ServiceId.SERVICE_ID_31801.getId());
        primaryKeys.setExternalServiceUserId(serviceAccessToken);

        entity.setPrimaryKeys(primaryKeys);
        entity.setDisplayServiceUserId(displayServiceUserId);

        dao.register(entity);
    }

    /**
     * 外部サービス会員情（オートデビットカード）更新
     *
     * @param connection コネクション
     * @param entity UserServiceEntity
     * @param displayServiceUserId 外部サービス会員情報(表示用)
     */
    private void updateUserService(final IHibernateConnection connection,
            final UserServiceEntity entity, final String displayServiceUserId) {

        entity.setDisplayServiceUserId(displayServiceUserId);

        new UserServiceDao(connection).update(entity);
    }

    /**
     * 会員－口座紐付け情報（オートデビットカード） 登録
     *
     * @param connection コネクション
     * @param req リクエストパラメータクラス(サービス登録)
     * @param encAccountNumber 口座番号（暗号化文字列）
     */
    private void insertUserAccountLink(final IHibernateConnection connection,
            final LinkUseInfoLogicReq req, final String encAccountNumber) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        UserAccountLinkDao dao = new UserAccountLinkDao(connection);
        UserAccountLinkEntity entity = new UserAccountLinkEntity();

        UserAccountLinkPrimaryKeys primaryKeys = new UserAccountLinkPrimaryKeys();

        primaryKeys.setUserId(getAccessTokenInfoEntity().getUserId());
        primaryKeys.setExternalServiceId(ServiceId.SERVICE_ID_31801.getId());

        entity.setUserAccountLinkPrimaryKeys(primaryKeys);
        entity.setBranchCode(req.getBranchNo());
        entity.setAccountNumber(encAccountNumber);
        entity.setAccountType(Integer.valueOf(req.getAccountType()));

        entity.setRegisterDate(nowDate);
        entity.setRegisterId(getAccessTokenInfoEntity().getUserId());
        entity.setRegisterKind(TableUpdateKind.PERSON.getCode());

        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        dao.register(entity);
    }

    /**
     * サービス別会員情報（オートデビットカード） 登録
     *
     * @param connection コネクション
     * @param req リクエストパラメータクラス(サービス登録)
     * @param externalServiceUserId 外部サービス会員情報ID
     * @param encAccountNumber 口座番号（暗号化文字列）
     */
    private void insertService31801User(final IHibernateConnection connection,
            final LinkUseInfoLogicReq req, final String externalServiceUserId,
            final String encAccountNumber) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        Service31801UserDao dao = new Service31801UserDao(connection);
        Service31801UserEntity entity = new Service31801UserEntity();

        entity.setExternalServiceUserId(externalServiceUserId);
        entity.setConfDate(nowDate);
        entity.setImageNo(req.getImageNo());
        entity.setBranchName(req.getBranchName());
        entity.setBranchCode(req.getBranchNo());
        entity.setAccountNumber(encAccountNumber);
        entity.setCardNo(req.getCardNo());
        entity.setDepositLinesKind(Integer.valueOf(req.getAccountType()));
        entity.setYukokigenYm(req.getExpireDate());

        entity.setRegisterDate(nowDate);
        entity.setRegisterId(getAccessTokenInfoEntity().getUserId());
        entity.setRegisterKind(TableUpdateKind.PERSON.getCode());

        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        dao.register(entity);
    }

    /**
     * 変更履歴、変更履歴詳細登録
     *
     * @param externalServiceUserId 外部サービス会員情報ID
     * @param existDisplayServiceUserId [DB取得 6]で取得した外部サービス会員情報ID(表示用)
     * @param displayServiceStr [処理 3]で取得した外部サービス会員情報ID(表示用)
     * @throws DataException データ例外
     */
    private void insertModify(String externalServiceUserId,
            String existDisplayServiceUserId, String displayServiceStr)
            throws DataException {

        // [内部I/F 9]変更履歴ID採番
        String userInfoHistoryId = getUserInfoHistory();

        // APIスコープを利用する
        IHibernateConnection connectionPR = null;
        boolean isCommit = false;
        try {

            // DBのセッション取得
            connectionPR = HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PRIVATE);

            connectionPR.beginTransaction();
            // サービス別会員情報変更履歴、サービス別会員情報変更履歴詳細テーブルの登録

            // [DB出力 7]サービス別会員情報変更履歴 登録
            insertService31801UserModifyHist(connectionPR, userInfoHistoryId,
                    externalServiceUserId);
            // [DB出力 8]サービス別会員情報変更履歴詳細 登録
            insertService31801UserModifyHistDetail(connectionPR,
                    userInfoHistoryId, existDisplayServiceUserId,
                    displayServiceStr);

            connectionPR.commit();
            isCommit = true;

        } finally {

            // コネクションクローズ
            if (connectionPR != null) {
                if (!isCommit) {
                    try {
                        connectionPR.rollback();
                    } catch (HibernateException he) {
                        // Nothing to do...
                    }
                }
                try {
                    connectionPR.close();
                } catch (HibernateException he) {
                    // Nothing to do...
                }
            }
        }
    }

    /**
     * 変更履歴ID採番を取得
     *
     * @throws DataException データエラー例外
     */
    private String getUserInfoHistory() throws DataException {

        try {
            return VirtualDebitApiUtility
                    .getId(VirtualdebitIndexIdCode.HISTORY_ID.getCode());

        } catch (UtilityException e) {
            // ID採番情報取得エラー
            if (e.getUtilResponseCode() == GetIdResult.SELECT_ERROR.getCode()) {
                throw new DataException(
                        new ApiError(ERR_CODE_90115,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] {
                                        VirtualdebitPlaceHolder.MODIFY_HIST_ID_INFO }),
                        e);

            } else { // システムエラー
                throw new FatalException(e);
            }
        }
    }

    /**
     * サービス別会員情報変更履歴の登録
     *
     * @param connection コネクション
     * @param userInfoHistoryId [内部IF 9]で取得したサービス別会員情報変更ID
     * @param externalServiceUserId 外部サービス会員情報ID
     */
    private void insertService31801UserModifyHist(
            final IHibernateConnection connection,
            final String userInfoHistoryId,
            final String externalServiceUserId) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        Service31801UserModifyHistDao service31801UserModifyHistDao = new Service31801UserModifyHistDao(
                connection);
        Service31801UserModifyHistEntity entity = new Service31801UserModifyHistEntity();

        entity.setUserInfoHistoryId(userInfoHistoryId);
        entity.setServiceUserId(externalServiceUserId);
        entity.setUpdateDate(nowDate);
        entity.setUpdateUserId(getAccessTokenInfoEntity().getUserId());
        entity.setUpdateKind(TableUpdateKind.PERSON.getCode());

        entity.setRegisterDate(nowDate);
        entity.setRegisterId(getAccessTokenInfoEntity().getUserId());
        entity.setRegisterKind(TableUpdateKind.PERSON.getCode());

        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        service31801UserModifyHistDao.register(entity);
    }

    /**
     * サービス別会員情報変更履歴詳細登録（更新履歴）の登録
     *
     * @param connection コネクション
     * @param userInfoHistoryId サービス別会員情報変更履歴ID
     * @param externalServiceUserId [DB取得 6]で取得した外部サービス会員情報ID(表示用)、または、null
     * @param displayServiceStr [処理 3]で取得した外部サービス会員情報(表示用)
     */
    private void insertService31801UserModifyHistDetail(
            final IHibernateConnection connection,
            final String userInfoHistoryId, final String externalServiceUserId,
            final String displayServiceStr) {

        Timestamp nowDate = DateUtility.getCurrentTime();

        Service31801UserModifyHistDetailDao service31801UserModifyHistDetailDao = new Service31801UserModifyHistDetailDao(
                connection);
        Service31801UserModifyHistDetailEntity entity = new Service31801UserModifyHistDetailEntity();
        Service31801UserModifyHistDetailPrimaryKeys service31801UserModifyHistDetailPrimaryKeys = new Service31801UserModifyHistDetailPrimaryKeys();
        service31801UserModifyHistDetailPrimaryKeys
                .setUserInfoHistoryId(userInfoHistoryId);
        service31801UserModifyHistDetailPrimaryKeys
                .setUserInfoHistoryDetailId("1");

        entity.setPrimaryKeys(service31801UserModifyHistDetailPrimaryKeys);
        entity.setContentId("001");
        entity.setBeforeContent(externalServiceUserId);
        entity.setAfterContent(displayServiceStr);

        entity.setRegisterDate(nowDate);
        entity.setRegisterId(getAccessTokenInfoEntity().getUserId());
        entity.setRegisterKind(TableUpdateKind.PERSON.getCode());

        entity.setModifyDate(nowDate);
        entity.setModifyId(getAccessTokenInfoEntity().getUserId());
        entity.setModifyKind(TableUpdateKind.PERSON.getCode());

        service31801UserModifyHistDetailDao.register(entity);
    }

    /**
     * レスポンス用XML作成
     *
     * @return LinkUseInfoLogicResXmlEntity
     */
    private LinkUseInfoLogicResXmlEntity createResponceXmlEntity() {

        // レスポンス用のXMLEntityを作成
        ResultXmlEntity resultXmlEntity = new ResultXmlEntity();
        resultXmlEntity.setCode(ProcResult.SUCCESS.getCode());

        LinkUseInfoLogicResXmlEntity releaseUseInfoLogicResXmlEntity = new LinkUseInfoLogicResXmlEntity();
        // レスポンス共通情報の設定
        releaseUseInfoLogicResXmlEntity.setResultXmlEntity(resultXmlEntity);

        return releaseUseInfoLogicResXmlEntity;
    }

    /**
     * 暗号化処理
     *
     * @param str 平文文字列
     * @param errCodeKeyError 暗号化鍵情報取得エラー
     * @param errCodeFatal 暗号化失敗
     * @return 暗号化文字列
     * @throws DataException データエラー
     */
    private String encryptStr(final String str, final String errCodeKeyError,
            final String errCodeFatal, final String placeHolder)
            throws DataException {
        String encStr = null;

        try {
            encStr = WalletApiCoreUtility.encryption(str,
                    EncryptionActionType.ENCRYPTION);
        } catch (UtilityException e) {
            // エラー内容判定
            if (e.getUtilResponseCode() == EncryptionResult.KEY_ERROR
                    .getCode()) {
                throw new DataException(
                        new ApiError(
                                VirtualdebitApiId.API_ID_31801101.getId()
                                        + errCodeKeyError,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] { PlaceHolder.PH_ENC_KEY_INFO }),
                        e.getCause());

            } else if (e.getUtilResponseCode() == EncryptionResult.FATAL
                    .getCode()) {
                throw new DataException(new ApiError(
                        VirtualdebitApiId.API_ID_31801101.getId()
                                + errCodeFatal,
                        MessageCode.E_00000_005_001.getCode(),
                        new Object[] { placeHolder }), e.getCause());
            } else {
                throw new FatalException(e);

            }
        }
        return encStr;
    }

    /**
     * 支店コード/口座番号/預金種目チェック
     *
     * @param branchNo 支店コード
     * @param encAccountNumber 暗号化した口座番号
     * @param accountType 預金種目区分
     * @param entity Service31701UserTransmissionDataEntity
     * @throws DnpApiLogicException 業務エラー例外
     */
    private void checkUserTransmissionData(final String branchNo,
            final String encAccountNumber, final String accountType,
            final Service31701UserTransmissionDataEntity entity)
            throws DnpApiLogicException {

        boolean matchFlg = true;
        if (!branchNo.equals(entity.getBranchCode())) {
            matchFlg = false;
        }
        if (matchFlg && !encAccountNumber.equals(entity.getAccountNumber())) {
            matchFlg = false;
        }
        if (matchFlg && !accountType
                .equals(String.valueOf(entity.getAccountType()))) {
            matchFlg = false;
        }

        if (!matchFlg) {
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_515.getCode(),
                    new ApiError(ERR_CODE_51501,
                            VirtualdebitMessageCode.E_31801_101_001.getCode()));
        }

    }

    /**
     * [処理 3]外部サービス会員情報（表示用）文字列の形成
     *
     * @param req リクエストパラメータクラス(サービス登録)
     * @param maskAccountNumber 口座番号（マスク）
     * @param maskImageNo 申込書イメージ番号（マスク）
     * @return 外部サービス会員情報（表示用）文字列
     */
    private String getDisplayServiceStr(LinkUseInfoLogicReq req,
            String maskAccountNumber, String maskImageNo) {

        StringJoiner list = new StringJoiner(COMMA);

        // 設定日時
        String dayStr = DateUtility.getFormattedCurrentTime();
        list.add(dayStr);

        // 支店名・支店No.
        String branchStr = req.getBranchName() + "（" + req.getBranchNo() + "）";
        list.add(branchStr);

        // 預金種別
        String accountTypeStr = AccountType.fromCode(req.getAccountType())
                .getName();
        list.add(accountTypeStr);

        // 口座番号
        list.add(maskAccountNumber);

        // カード番号
        list.add(MASK + req.getCardNo());

        // 申込書イメージ番号
        list.add(maskImageNo);

        return list.toString();
    }
}
