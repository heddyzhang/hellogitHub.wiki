<pre>
package jp.co.dnp.wallet.api.mizuho.service.core.logic;

import org.apache.commons.lang3.StringUtils;
import org.hibernate.HibernateException;

import jp.co.dnp.wallet.api.base.code.ApiResultCd;
import jp.co.dnp.wallet.api.base.logic.BaseApiLogic;
import jp.co.dnp.wallet.api.base.logic.resparam.BaseApiLogicRes;
import jp.co.dnp.wallet.api.base.utility.WalletApiBaseUtility;
import jp.co.dnp.wallet.api.core.code.CheckUserStateResult;
import jp.co.dnp.wallet.api.core.code.JudgeExternalServiceActiveResult;
import jp.co.dnp.wallet.api.core.code.JudgeExternalServiceUseResult;
import jp.co.dnp.wallet.api.core.code.MessageCode;
import jp.co.dnp.wallet.api.core.code.PlaceHolderCore;
import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.code.TableUpdateKind;
import jp.co.dnp.wallet.api.core.domain.dao.UserDeviceInfoDao;
import jp.co.dnp.wallet.api.core.domain.dao.UserInfoDao;
import jp.co.dnp.wallet.api.core.domain.dao.WalletApiCallHistDao;
import jp.co.dnp.wallet.api.core.domain.dao.WalletUserInfoDao;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.domain.database.IHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.entity.AccessTokenInfoEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserDeviceInfoEntity;
import jp.co.dnp.wallet.api.core.domain.entity.UserInfoEntity;
import jp.co.dnp.wallet.api.core.domain.lang.DBException;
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
import jp.co.dnp.wallet.api.mizuho.service.core.reqparam.BaseServiceLogicReq;
import jp.co.dnp.wallet.api.reqparam.IApiReq;
import jp.co.dnp.wallet.api.shoppayment.core.code.ShoppaymentMessageCode;

/**
 * オートデビット口座・オートデビットカード・みずほダイレクト共通ロジック基底クラス<br>
 */
public abstract class BaseServiceLogic extends BaseApiLogic {

    // --------------------------------------------------------------------------------
    // 外部サービス利用判定(外部サービスアクティブ判定)
    // --------------------------------------------------------------------------------

    /** 外部サービス利用判定 メンテナンス中エラー */
    protected static final String CODE_80101 = ProcResult.RESULT_CODE_801
            .getCode() + "01";

    /** 外部サービス利用判定 利用停止エラー */
    protected static final String CODE_80201 = ProcResult.RESULT_CODE_802
            .getCode() + "01";

    /** 外部サービス利用判定 利用不可エラー */
    protected static final String CODE_80301 = ProcResult.RESULT_CODE_803
            .getCode() + "01";

    /** 外部サービス利用判定 データエラー */
    protected static final String CODE_90103 = ProcResult.ERROR.getCode()
            + "03";

    /** ウォレットAPI呼び出し履歴更新時エラー（１件以外更新） */
    private static final String ERR_CODE_HYPHEN01 = "---01";

    /** サービスのリクエスト */
    private BaseServiceLogicReq inparam = null;

    /** アクセストークン */
    private AccessTokenInfoEntity accessTokenInfoEntity = null;

    /** ウォレット会員情報 */
    private WalletUserInfoDto walletUserInfoDto = null;

    @Override
    protected final IApiReq getApiReq() {
        return this.inparam;
    }

    /**
     * @return inparam
     */
    public final BaseServiceLogicReq getInparam() {
        return inparam;
    }

    /**
     * @return accessTokenInfoEntity
     */
    public final AccessTokenInfoEntity getAccessTokenInfoEntity() {
        return accessTokenInfoEntity;
    }

    /**
     * @return walletUserInfoDto
     */
    public final WalletUserInfoDto getWalletUserInfoDto() {
        return walletUserInfoDto;
    }

    /**
     * {@inheritDoc}
     */
    @Override
    protected final ILogicRes executeMain(final IApiReq param)
            throws ApiException {

        BaseApiLogicRes apiRes = (BaseApiLogicRes) iLogicRes;

        // トランザクションIDの採番
        this.setTransactionId(this.getBaseWalletSysId());

        // 処理日時として、現在日時を取得する。
        this.setExecuteDate(DateUtility.getCurrentTime());

        // リクエストパラメータ取得
        inparam = (BaseServiceLogicReq) param;

        // ウォレットAPI呼び出し履歴の初期登録
        this.insertBaseWalletApiCallHist(inparam, apiRes);

        // アプリケーションバージョンパラメータチェック
        inparam.validateApplicationVersion();

        // コネクション取得
        IHibernateConnection connection = HibernateManager
                .getConnection(HibernateManager.CONNECTION_TYPE_PUBLIC);
        boolean isCommited = false;
        try {

            // アプリバージョンのバージョンチェック
            checkBaseApplicationVersion(connection,
                    inparam.getApplicationVersion(),
                    Integer.parseInt(inparam.getDeviceType()));

            // パラメータチェック
            inparam.validate();

            // アクセストークン有効チェック
            accessTokenInfoEntity = this.getBaseAccessToken(connection,
                    inparam.getAccessToken());

            // アクセストークン要求スコープチェック
            checkBaseAccessTokenScope(accessTokenInfoEntity.getRequestScope(),
                    getRequestScope());

            // ウォレット会員情報の取得
            walletUserInfoDto = this.getBaseWalletUserInfo(connection,
                    accessTokenInfoEntity.getUserId(), false);
            this.setUserId(accessTokenInfoEntity.getUserId());
            UserInfoEntity userInfoEntity = walletUserInfoDto
                    .getUserInfoEntity();
            UserDeviceInfoEntity userDeviceInfoEntity = walletUserInfoDto
                    .getUserDeviceInfoEntity();
            // ウォレット会員最終アクセス履歴登録
            if (StringUtils.isNotEmpty(this.getUserId())) {
                WalletApiBaseUtility.insertAndUpdateUserLastAccessHist(
                        this.getUserId(), this.getExecuteDate());
            }

            // 会員状態チェック（退会、利用停止会員はエラー）
            checkBaseUserState(userInfoEntity);

            // アクセス端末チェック（端末変更中でない場合、登録端末以外エラー）
            checkBaseAccessDevice(userDeviceInfoEntity, inparam.getDeviceId(),
                    Integer.parseInt(inparam.getDeviceType()));

            // ウォレット端末情報更新
            connection.beginTransaction();
            this.updateUserDeviceInfo(connection, userDeviceInfoEntity);
            connection.commit();
            isCommited = true;

        } finally {
            if (connection != null) {
                // ロールバック
                if (!isCommited) {
                    try {
                        connection.rollback();
                    } catch (HibernateException he) {
                        // Nothing to do...;
                    }
                }
                // セッションクローズ
                try {
                    connection.close();
                } catch (HibernateException he) {
                    // Nothing to do...
                }
            }
        }

        ILogicRes res = this.executeMainLogic();

        // 取得した内容でレスポンスを作成する。
        apiRes.setLogString(res.getStringDataForLog());
        apiRes.setServiceXMLResponce(res.getXMLResponse());

        int resCode = ApiResultCd.FAIL.getCode();
        if (ProcResult.SUCCESS.getCode().equals(res.getResultCode())) {
            resCode = ApiResultCd.SUCCESS.getCode();
        }

        // ウォレットAPI呼び出し履歴の更新
        this.updateWalletApiCallHist(inparam, apiRes, resCode);

        return apiRes;
    }

    /**
     * 各Actionで実装すべき、RequestScopeの設定
     *
     * @return RequestScope
     */
    protected abstract String getRequestScope();

    /**
     * 各Actionで実装すべき、メインメソッド
     *
     * @return APIレスポンスクラス
     * @throws ApiException APIのExceptionのベースクラス
     */
    protected abstract ILogicRes executeMainLogic() throws ApiException;

    /**
     * エラー処理を行う。 レスポンスが処理結果コードのみでないAPIはオーバーライドして個別実装する。
     *
     * @param param 本体APIロジックリクエスト
     * @param exception APIのExceptionのベースクラス
     */
    protected final void errProc(final IApiReq param,
            final ApiException exception) {

        ResultXmlEntity result = new ResultXmlEntity();
        result.setCode(exception.getResultCode());

        if (getEntity() != null) {
            getEntity().setResultXmlEntity(result);
        }

        BaseApiLogicRes baseApiLogicRes = (BaseApiLogicRes) iLogicRes;
        baseApiLogicRes.setEntity(getEntity());

        try {
            if (exception instanceof DnpApiLogicException) {
                getLogger().error(exception);
            } else {
                getLogger().fatal(exception);
            }
        } catch (ApiException e) {
            // Logのみ出力
            try {
                getLogger().fatal(e);
            } catch (ApiException ae) {
                // Nothing to do...
            }
        }

        // ウォレットAPI呼び出し履歴の更新
        this.updateWalletApiCallHistErrProc(inparam, baseApiLogicRes);
    }

    /**
     * 履歴登録(エラー処理)
     *
     * @param param 本体APIロジックリクエスト
     * @param baseApiLogicRes 本体APIロジックレスポンス
     */
    private void updateWalletApiCallHistErrProc(final IApiReq param,
            final BaseApiLogicRes baseApiLogicRes) {
        // 履歴登録
        try {
            // トランザクションIDがnullの場合は登録しない(主キーなので登録できない)
            if (!StringUtils.isEmpty(getTransactionId())) {
                updateWalletApiCallHist(param, baseApiLogicRes,
                        ApiResultCd.FAIL.getCode());
            }
        } catch (ApiException e) {
            // Logのみ出力
            try {
                if (e instanceof DnpApiLogicException) {
                    getLogger().error(e);
                } else {
                    getLogger().fatal(e);
                }
            } catch (ApiException ae) {
                // Nothing to do...
            }
        } catch (HibernateException e) {
            // Logのみ出力
            try {
                getLogger().fatal(
                        new DBException(
                                new ApiError(
                                        this.getErrorCode(this.getApiId(),
                                                CODE_901FF),
                                        MessageCode.E_00000_001_002.getCode()),
                                e));
            } catch (ApiException ae) {
                // Nothing to do...
            }
        } catch (Throwable e) {
            // Logのみ出力
            try {
                getLogger().fatal(
                        new DBException(
                                new ApiError(
                                        this.getErrorCode(this.getApiId(),
                                                CODE_999FF),
                                        MessageCode.E_00000_001_001.getCode()),
                                e));
            } catch (ApiException ae) {
                // Nothing to do...
            }
        }
    }

    /**
     * エラーコードを生成する
     *
     * @param apiId API-ID
     * @param errCode エラーコードのうちAPI-IDを除いたコード
     * @return エラーコード
     */
    private String getErrorCode(final String apiId, final String errCode) {
        StringBuilder sb = new StringBuilder();
        sb.append(apiId);
        sb.append(errCode);
        return sb.toString();

    }

    /**
     * ウォレット会員端末情報を更新する
     *
     * @param connection DBコネクション
     * @param userDeviceInfoEntity 更新対象ウォレット会員端末オブジェクト
     * @throws ApiException エラー
     */
    private void updateUserDeviceInfo(final IHibernateConnection connection,
            final UserDeviceInfoEntity userDeviceInfoEntity)
            throws ApiException {

        userDeviceInfoEntity.setUseAppVersion(inparam.getApplicationVersion());

        userDeviceInfoEntity.setModifyId(this.getUserId());
        userDeviceInfoEntity.setModifyKind(TableUpdateKind.PERSON.getCode());
        userDeviceInfoEntity.setModifyDate(DateUtility.getCurrentTime());

        UserDeviceInfoDao userDeviceInfoDao = new UserDeviceInfoDao(connection);
        userDeviceInfoDao.update(userDeviceInfoEntity);
    }

    /**
     * ウォレットAPI呼び出し履歴の登録 個別の値を設定するため各API側でオーバーライドする
     *
     * @param param 本体APIロジックリクエスト
     * @param iLogicRes 本体APIロジックレスポンス
     * @param resCode 処理結果コード
     * @throws ApiException APIのExceptionのベースクラス
     */
    private void updateWalletApiCallHist(final IApiReq param,
            final ILogicRes iLogicRes, final int resCode) throws ApiException {

        // パラメータがない場合は何もしない
        if (this.getApiReq() == null) {
            return;
        }
        IHibernateConnection connection = null;
        try {

            // DBのセッション取得
            connection = HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PRIVATE);

            connection.beginTransaction();
            boolean isCommit = false;
            try {

                WalletApiCallHistDao walletApiCallHistDao = new WalletApiCallHistDao(
                        connection);
                int updateCnt = walletApiCallHistDao.updateForCallApiInfo(
                        getUserId(), resCode, iLogicRes.getStringDataForLog(),
                        this.getUserId(), this.getTransactionId());

                // 更新件数が不正な場合
                if (updateCnt != 1) {
                    getLogger().error(this.getErrorCode(this.getApiId(),
                            ERR_CODE_HYPHEN01), "", new ApiException());
                }

                connection.commit();
                isCommit = true;
            } finally {
                if (!isCommit) {
                    try {
                        connection.rollback();
                    } catch (HibernateException he) {
                        // Nothing to do...
                    }
                }
            }
        } finally {
            // コネクションクローズ
            if (connection != null) {
                try {
                    connection.close();
                } catch (HibernateException he) {
                    // Nothing to do...
                }
            }
        }
    }

    /**
     * ウォレット会員情報の取得（レコードロック）
     *
     * <pre>
     * ウォレット会員情報とウォレット会員端末情報を取得＆レコードロックします。
     * ウォレット会員情報の存在チェック（Entityのnullチェック）を実施します。
     * →ウォレット会員端末情報の存在チェックは実施しないためご注意ください。
     * →後続処理でウォレット会員端末情報を利用しない機能のみ、本メソッドを利用してください。
     * </pre>
     *
     * @param userId ウォレット会員ID
     * @param errCode ウォレット会員情報取得エラー
     * @param connection IHibernateConnection
     * @return WalletUserInfoDto
     * @throws DnpApiLogicException 業務エラー例外
     */
    protected final WalletUserInfoDto getWalletUserInfoDto(final String userId,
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
    protected final void checkUserState(final UserInfoEntity userInfoEntity,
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

    /**
     * ウォレット会員情報の取得（レコードロック）
     *
     * @param userId ウォレット会員ID
     * @param errCode ウォレット会員情報取得エラー
     * @param connection IHibernateConnection
     * @return UserInfoEntity ウォレット会員情報
     * @throws DnpApiLogicException 業務エラー例外
     */
    protected final UserInfoEntity getWalletUserInfo(final String userId,
            final String errCode, final IHibernateConnection connection)
            throws DnpApiLogicException {

        UserInfoEntity userInfoEntity = null;
        UserInfoDao userInfoDao = new UserInfoDao(connection);
        userInfoEntity = userInfoDao.getAndLock(userId, false);

        // ウォレット会員情報取得件数が0件の場合
        if (userInfoEntity == null) {
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_701.getCode(),
                    new ApiError(errCode,
                            ShoppaymentMessageCode.E_00000_900_018.getCode()));
        }

        return userInfoEntity;
    }

    /**
     * ウォレットAPI呼び出し履歴の登録 個別の値を設定するため各API側でオーバーライドする
     *
     * @param param 本体APIロジックリクエスト
     * @param iLogicRes 本体APIロジックレスポンス
     */
    protected final void insertBaseWalletApiCallHist(final IApiReq param,
            final ILogicRes iLogicRes) {
        // パラメータがない場合は何もしない
        if (this.getApiReq() == null) {
            return;
        }
        IHibernateConnection connection = null;
        try {

            // DBのセッション取得
            connection = HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PRIVATE);

            connection.beginTransaction();
            boolean isCommit = false;
            try {
                // ウォレットAPI呼び出し履歴の登録
                WalletApiBaseUtility.insertWalletApiCallHist(
                        this.getTransactionId(), null, this.getSepId(), 1,
                        this.getApiReq().getStringDataForLog(), null,
                        this.getExecuteDate(), connection);

                connection.commit();
                isCommit = true;
            } finally {
                if (!isCommit) {
                    try {
                        connection.rollback();
                    } catch (HibernateException he) {
                        // Nothing to do...
                    }
                }
            }
        } finally {
            // コネクションクローズ
            if (connection != null) {
                try {
                    connection.close();
                } catch (HibernateException he) {
                    // Nothing to do...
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
     * @param serviceId サービスID
     * @throws ApiException API例外
     */
    protected final void judgeExternalServiceUse(final String serviceId)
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
     * 外部サービス利用判定
     * <p>
     * エラーコード、チェック内容は以下の通り<br>
     * 80101:メンテナンス中<br>
     * 80201:利用停止状態<br>
     * 80301:利用不可状態<br>
     * 90102:データベースエラー<br>
     *
     * @param serviceId サービスID
     * @param userId ウォレット会員ID
     * @throws ApiException API例外
     */
    protected final void judgeExternalServiceUse(final String serviceId,
            final String userId) throws ApiException {

        IHibernateConnection connection = null;
        try {
            connection = HibernateManager
                    .getConnection(HibernateManager.CONNECTION_TYPE_PRIVATE);

            this.judgeExternalServiceUse(connection, serviceId, userId);

        } finally {
            if (connection != null) {
                try {
                    connection.close();
                } catch (HibernateException e) {
                    // ignore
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
    protected final void judgeExternalServiceUse(
            final IHibernateConnection connection, final String serviceId)
            throws ApiException {

        JudgeExternalServiceActiveResult ret;
        try {

            ret = WalletApiCoreUtility.judgeExternalServiceActive(serviceId,
                    connection);
        } catch (UtilityException e) {

            if (e.getUtilResponseCode() == JudgeExternalServiceActiveResult.DATA_ERROR
                    .getCode()) {
                // データエラー
                throw new DataException(
                        new ApiError(this.getApiId() + CODE_90103,
                                MessageCode.E_00000_001_008.getCode()),
                        e);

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
                    new ApiError(this.getApiId() + CODE_80101,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        case UNAVAILABLE: // 利用不可状態
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_803.getCode(),
                    new ApiError(this.getApiId() + CODE_80301,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        default:
            throw new FatalException(Integer.toString(ret.getCode()));
        }
    }

    /**
     * 外部サービス利用判定
     * <p>
     * エラーコード、チェック内容は以下の通り<br>
     * 80101:メンテナンス中<br>
     * 80201:利用停止状態<br>
     * 80301:利用不可状態<br>
     * 90102:データベースエラー<br>
     *
     * @param connection コネクション
     * @param serviceId サービスID
     * @param userId ウォレット会員ID
     * @throws ApiException API例外
     */
    protected final void judgeExternalServiceUse(
            final IHibernateConnection connection, final String serviceId,
            final String userId) throws ApiException {

        JudgeExternalServiceUseResult ret;
        try {
            ret = WalletApiCoreUtility.judgeExternalServiceUse(serviceId,
                    userId, connection);

        } catch (UtilityException e) {

            if (e.getUtilResponseCode() == JudgeExternalServiceUseResult.DATA_ERROR
                    .getCode()) { // データエラー
                throw new DataException(
                        new ApiError(this.getApiId() + CODE_90103,
                                MessageCode.E_00000_001_008.getCode()),
                        e);
            } else { // システムエラー
                throw new FatalException(e);
            }

        }

        switch (ret) {
        case SUCCESS: // 正常
            break; // ok

        case MAINTENANCE: // メンテナンス中
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_801.getCode(),
                    new ApiError(this.getApiId() + CODE_80101,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        case USE_STOP: // 利用停止状態
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_802.getCode(),
                    new ApiError(this.getApiId() + CODE_80201,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        case UNAVAILABLE: // 利用不可状態
            throw new DnpApiLogicException(ProcResult.RESULT_CODE_803.getCode(),
                    new ApiError(this.getApiId() + CODE_80301,
                            MessageCode.E_00000_001_005.getCode(),
                            new Object[] { serviceId }));

        default:
            throw new FatalException(Integer.toString(ret.getCode()));
        }
    }

    /**
     * レスポンス取得
     *
     * @return iLogicRes
     */
    protected final ILogicRes getILogicRes() {
        return iLogicRes;
    }
}
</pre>
<pre>
package jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam;

import java.util.HashMap;
import java.util.List;

import javax.servlet.http.HttpServletRequest;

import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.code.ValidatorResult;
import jp.co.dnp.wallet.api.core.dto.ApiError;
import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.mizuho.service.core.reqparam.BaseServiceLogicReq;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiId;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitRequestParameterId;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.utility.VirutalDebitValidator;
import jp.co.dnp.wallet.api.reqparam.IApiReq;

/**
 * リクエストパラメータクラス
 */
public class LinkUseInfoLogicReq extends BaseServiceLogicReq
        implements IApiReq {

    /** 銀行コード */
    private String bankNo;

    /** 支店コード */
    private String branchNo;

    /** 支店名 */
    private String branchName;

    /** 預金種目区分 */
    private String accountType;

    /** 口座番号(10桁) */
    private String accountNo;

    /** カード番号(下4桁) */
    private String cardNo;

    /** 有効期限 */
    private String expireDate;

    /** 申込書イメージ番号 */
    private String imageNo;

    /** エラーコード 401 */
    private static final String ERR_CODE_401 = VirtualdebitApiId.API_ID_31801101
            .getId() + ProcResult.RESULT_CODE_401.getCode();

    /**
     * （サービス登録）パラメータ不正：銀行コード必須エラー
     */
    private static final String ERR_CODE_40116 = ERR_CODE_401 + "16";
    /**
     * （サービス登録）パラメータ不正：銀行コード桁数エラー
     */
    private static final String ERR_CODE_40117 = ERR_CODE_401 + "17";
    /**
     * （サービス登録）パラメータ不正：銀行コード種別エラー
     */
    private static final String ERR_CODE_40118 = ERR_CODE_401 + "18";

    /**
     * （サービス登録）パラメータ不正：支店コード必須エラー
     */
    private static final String ERR_CODE_40119 = ERR_CODE_401 + "19";
    /**
     * （サービス登録）パラメータ不正：支店コード桁数エラー
     */
    private static final String ERR_CODE_40120 = ERR_CODE_401 + "20";
    /**
     * （サービス登録）パラメータ不正：支店コード種別エラー
     */
    private static final String ERR_CODE_40121 = ERR_CODE_401 + "21";
    /**
     * （サービス登録）パラメータ不正：支店名必須エラー
     */
    private static final String ERR_CODE_40122 = ERR_CODE_401 + "22";
    /**
     * （サービス登録）パラメータ不正：支店名桁数エラー
     */
    private static final String ERR_CODE_40123 = ERR_CODE_401 + "23";
    /**
     * （サービス登録）パラメータ不正：預金種目区分必須エラー
     */
    private static final String ERR_CODE_40124 = ERR_CODE_401 + "24";
    /**
     * （サービス登録）パラメータ不正：預金種目区分桁数エラー
     */
    private static final String ERR_CODE_40125 = ERR_CODE_401 + "25";
    /**
     * （サービス登録）パラメータ不正：預金種目区分種別エラー
     */
    private static final String ERR_CODE_40126 = ERR_CODE_401 + "26";
    /**
     * （サービス登録）パラメータ不正：口座番号(10桁)必須エラー
     */
    private static final String ERR_CODE_40127 = ERR_CODE_401 + "27";
    /**
     * （サービス登録）パラメータ不正：口座番号(10桁)桁数エラー
     */
    private static final String ERR_CODE_40128 = ERR_CODE_401 + "28";
    /**
     * （サービス登録）パラメータ不正：口座番号(10桁)種別エラー
     */
    private static final String ERR_CODE_40129 = ERR_CODE_401 + "29";
    /**
     * （サービス登録）パラメータ不正：カード番号(下4桁)必須エラー
     */
    private static final String ERR_CODE_40130 = ERR_CODE_401 + "30";
    /**
     * （サービス登録）パラメータ不正：カード番号(下4桁)桁数エラー
     */
    private static final String ERR_CODE_40131 = ERR_CODE_401 + "31";
    /**
     * （サービス登録）パラメータ不正：カード番号(下4桁)種別エラー
     */
    private static final String ERR_CODE_40132 = ERR_CODE_401 + "32";
    /**
     * （サービス登録）パラメータ不正：有効期限必須エラー
     */
    private static final String ERR_CODE_40133 = ERR_CODE_401 + "33";
    /**
     * （サービス登録）パラメータ不正：有効期限桁数エラー
     */
    private static final String ERR_CODE_40134 = ERR_CODE_401 + "34";
    /**
     * （サービス登録）パラメータ不正：有効期限種別エラー
     */
    private static final String ERR_CODE_40135 = ERR_CODE_401 + "35";
    /**
     * （サービス登録）パラメータ不正：有効期限書式エラー
     */
    private static final String ERR_CODE_40136 = ERR_CODE_401 + "36";
    /**
     * （サービス登録）パラメータ不正：申込書イメージ番号必須エラー
     */
    private static final String ERR_CODE_40137 = ERR_CODE_401 + "37";
    /**
     * （サービス登録）パラメータ不正：申込書イメージ番号桁数エラー
     */
    private static final String ERR_CODE_40138 = ERR_CODE_401 + "38";
    /**
     * （サービス登録）パラメータ不正：申込書イメージ番号種別エラー
     */
    private static final String ERR_CODE_40139 = ERR_CODE_401 + "39";

    @Override
    public final void parseExtensionReqParamService() throws ApiException {

        HttpServletRequest request = getRequest();
        setBankNo(request
                .getParameter(VirtualdebitRequestParameterId.BANK_NO.getId()));
        setBranchNo(request.getParameter(
                VirtualdebitRequestParameterId.BRANCH_NO.getId()));
        setBranchName(request.getParameter(
                VirtualdebitRequestParameterId.BRANCH_NAME.getId()));
        setAccountType(request.getParameter(
                VirtualdebitRequestParameterId.ACCOUNT_TYPE.getId()));
        setAccountNo(request.getParameter(
                VirtualdebitRequestParameterId.ACCOUNT_NO.getId()));
        setCardNo(request
                .getParameter(VirtualdebitRequestParameterId.CARD_NO.getId()));
        setExpireDate(request.getParameter(
                VirtualdebitRequestParameterId.EXPIRE_DATE.getId()));
        setImageNo(request
                .getParameter(VirtualdebitRequestParameterId.IMAGE_NO.getId()));

    }

    @Override
    public final List<ApiException> validateInputParam() throws ApiException {
        // 画面入力パラメータなし
        return null;
    }

    @Override
    public final String getExtensionItem(final int itemId) {
        // 拡張用の項目は存在しないので何もしない
        return null;
    }

    @Override
    public final void setExtensionItem(final int itemId, final String item) {
        // 拡張用の項目は存在しないので何もしない
    }

    @Override
    public final String getApiId() {
        return VirtualdebitApiId.API_ID_31801101.getId();
    }

    /** エラーコードマップ：銀行コード */
    private static final HashMap<ValidatorResult, String> ERR_MAP_BANK_NO = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_BANK_NO.put(ValidatorResult.REQUISITE_ERROR, ERR_CODE_40116);
        /** 桁数エラー */
        ERR_MAP_BANK_NO.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40117);
        /** 種別エラー */
        ERR_MAP_BANK_NO.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40118);
    }

    /** エラーコードマップ：支店コード */
    private static final HashMap<ValidatorResult, String> ERR_MAP_BRANCH_NO = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_BRANCH_NO.put(ValidatorResult.REQUISITE_ERROR, ERR_CODE_40119);
        /** 桁数エラー */
        ERR_MAP_BRANCH_NO.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40120);
        /** 種別エラー */
        ERR_MAP_BRANCH_NO.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40121);
    }

    /** エラーコードマップ：支店名 */
    private static final HashMap<ValidatorResult, String> ERR_MAP_BRANCH_NAME = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_BRANCH_NAME.put(ValidatorResult.REQUISITE_ERROR,
                ERR_CODE_40122);
        /** 桁数エラー */
        ERR_MAP_BRANCH_NAME.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40123);
    }

    /** エラーコードマップ：預金種目区分 */
    private static final HashMap<ValidatorResult, String> ERR_MAP_ACCOUNT_TYPE = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_ACCOUNT_TYPE.put(ValidatorResult.REQUISITE_ERROR,
                ERR_CODE_40124);
        /** 桁数エラー */
        ERR_MAP_ACCOUNT_TYPE.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40125);
        /** 種別エラー */
        ERR_MAP_ACCOUNT_TYPE.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40126);
    }

    /** エラーコードマップ：口座番号(10桁) */
    private static final HashMap<ValidatorResult, String> ERR_MAP_ACCOUNT_NO = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_ACCOUNT_NO.put(ValidatorResult.REQUISITE_ERROR, ERR_CODE_40127);
        /** 桁数エラー */
        ERR_MAP_ACCOUNT_NO.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40128);
        /** 種別エラー */
        ERR_MAP_ACCOUNT_NO.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40129);
    }

    /** エラーコードマップ：カード番号(下4桁) */
    private static final HashMap<ValidatorResult, String> ERR_MAP_CARD_NO = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_CARD_NO.put(ValidatorResult.REQUISITE_ERROR, ERR_CODE_40130);
        /** 桁数エラー */
        ERR_MAP_CARD_NO.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40131);
        /** 種別エラー */
        ERR_MAP_CARD_NO.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40132);
    }

    /** エラーコードマップ：有効期限 */
    private static final HashMap<ValidatorResult, String> ERR_MAP_EXPIRE_DATE = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_EXPIRE_DATE.put(ValidatorResult.REQUISITE_ERROR,
                ERR_CODE_40133);
        /** 桁数エラー */
        ERR_MAP_EXPIRE_DATE.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40134);
        /** 種別エラー */
        ERR_MAP_EXPIRE_DATE.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40135);
        /** 書式エラー */
        ERR_MAP_EXPIRE_DATE.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40136);
    }

    /** エラーコードマップ：申込書イメージ番号 */
    private static final HashMap<ValidatorResult, String> ERR_MAP_IMAGE_NO = new HashMap<ValidatorResult, String>();
    static {
        /** 必須エラー */
        ERR_MAP_IMAGE_NO.put(ValidatorResult.REQUISITE_ERROR, ERR_CODE_40137);
        /** 桁数エラー */
        ERR_MAP_IMAGE_NO.put(ValidatorResult.LENGTH_ERROR, ERR_CODE_40138);
        /** 種別エラー */
        ERR_MAP_IMAGE_NO.put(ValidatorResult.TYPE_ERROR, ERR_CODE_40139);
    }

    @Override
    protected final void validateService() throws ApiException {
        // 銀行コード
        validateBankNo();
        // 支店コード
        validateBranchNo();
        // 支店名
        validateBranchName();
        // 預金種目区分
        validateAccountType();
        // 口座番号(10桁)
        validateAccountNo();
        // カード番号(下4桁)
        validateCardNo();
        // 有効期限
        validateExpireDate();
        // 申込書イメージ番号
        validateImageNo();
    }

    /**
     * bankNo を取得する。
     *
     * @return bankNo
     */
    public final String getBankNo() {
        return bankNo;
    }

    /**
     * bankNo を設定する。
     *
     * @param bankNo
     */
    public final void setBankNo(final String bankNo) {
        this.bankNo = bankNo;
    }

    /**
     * branchNo を取得する。
     *
     * @return branchNo
     */
    public final String getBranchNo() {
        return branchNo;
    }

    /**
     * branchNo を設定する。
     *
     * @param branchNo
     */
    public final void setBranchNo(final String branchNo) {
        this.branchNo = branchNo;
    }

    /**
     * branchName を取得する。
     *
     * @return branchName
     */
    public final String getBranchName() {
        return branchName;
    }

    /**
     * branchName を設定する。
     *
     * @param branchName
     */
    public final void setBranchName(final String branchName) {
        this.branchName = branchName;
    }

    /**
     * accountType を取得する。
     *
     * @return accountType
     */
    public final String getAccountType() {
        return accountType;
    }

    /**
     * accountType を設定する。
     *
     * @param accountType
     */
    public final void setAccountType(final String accountType) {
        this.accountType = accountType;
    }

    /**
     * accountNo を取得する。
     *
     * @return accountNo
     */
    public final String getAccountNo() {
        return accountNo;
    }

    /**
     * accountNo を設定する。
     *
     * @param accountNo
     */
    public final void setAccountNo(final String accountNo) {
        this.accountNo = accountNo;
    }

    /**
     * cardNo を取得する。
     *
     * @return cardNo
     */
    public final String getCardNo() {
        return cardNo;
    }

    /**
     * cardNo を設定する。
     *
     * @param cardNo
     */
    public final void setCardNo(final String cardNo) {
        this.cardNo = cardNo;
    }

    /**
     * expireDate を取得する。
     *
     * @return expireDate
     */
    public final String getExpireDate() {
        return expireDate;
    }

    /**
     * expireDate を設定する。
     *
     * @param expireDate
     */
    public final void setExpireDate(final String expireDate) {
        this.expireDate = expireDate;
    }

    /**
     * imageNo を取得する。
     *
     * @return imageNo
     */
    public final String getImageNo() {
        return imageNo;
    }

    /**
     * imageNo を設定する。
     *
     * @param imageNo
     */
    public final void setImageNo(final String imageNo) {
        this.imageNo = imageNo;
    }

    /**
     * 銀行コード チェック
     *
     * @throws ApiException エラー
     */
    private final void validateBankNo() throws ApiException {
        ApiError apiError = VirutalDebitValidator.validBankNo(this.bankNo);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_BANK_NO);
    }

    /**
     * 支店コード チェック
     *
     * @throws ApiException エラー
     */
    private final void validateBranchNo() throws ApiException {
        ApiError apiError = VirutalDebitValidator.validBranchNo(this.branchNo);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_BRANCH_NO);
    }

    /**
     * 支店名 チェック
     *
     * @throws ApiException エラー
     */
    private final void validateBranchName() throws ApiException {
        ApiError apiError = VirutalDebitValidator
                .validBranchName(this.branchName);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_BRANCH_NAME);
    }

    /**
     * 預金種目区分 チェック
     *
     * @throws ApiException エラー
     */
    private final void validateAccountType() throws ApiException {
        ApiError apiError = VirutalDebitValidator
                .validAccountType(this.accountType);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_ACCOUNT_TYPE);
    }

    /**
     * 口座番号(10桁) チェック
     *
     * @throws ApiException エラー
     */
    private final void validateAccountNo() throws ApiException {
        ApiError apiError = VirutalDebitValidator
                .validAccountNo(this.accountNo);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_ACCOUNT_NO);
    }

    /**
     * カード番号(下4桁) チェック
     *
     * @throws ApiException エラー
     */
    private final void validateCardNo() throws ApiException {
        ApiError apiError = VirutalDebitValidator.validCardNo(this.cardNo);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_CARD_NO);
    }

    /**
     * 有効期限 チェック
     *
     * @throws ApiException エラー
     */
    private final void validateExpireDate() throws ApiException {
        ApiError apiError = VirutalDebitValidator
                .validExpireDate(this.expireDate);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_EXPIRE_DATE);
    }

    /**
     * 申込書イメージ番号 チェック
     *
     * @throws ApiException エラー
     */
    private final void validateImageNo() throws ApiException {
        ApiError apiError = VirutalDebitValidator.validImageNo(this.imageNo);
        this.checkApiErrorForDnpApiLogicExcetpion(apiError,
                ProcResult.RESULT_CODE_401.getCode(), ERR_MAP_IMAGE_NO);
    }

}
</pre>

package jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity;

import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlRootElement;

import jp.co.dnp.wallet.api.core.logic.resparam.xmlentity.WalletApiResXmlEntity;

/**
 * カードサービス登録レスポンスエンティテイ
 */
@XmlAccessorType(XmlAccessType.FIELD)
@XmlRootElement(name = "response")
public class LinkUseInfoLogicResXmlEntity extends WalletApiResXmlEntity {

    /**
     * serialVersionUID
     */
    private static final long serialVersionUID = 1L;

}
package jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam;

import jp.co.dnp.wallet.api.mizuho.service.core.logic.BaseApiNonMaskLogicRes;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.LinkUseInfoLogicResXmlEntity;

/**
 * レスポンスパラメータクラス
 */
public class LinkUseInfoLogicRes
        extends BaseApiNonMaskLogicRes<LinkUseInfoLogicResXmlEntity> {

}

package jp.co.dnp.wallet.api.service.virtualdebit.action;

import java.io.PrintWriter;
import java.sql.Timestamp;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts2.ServletActionContext;
import org.apache.struts2.interceptor.ServletResponseAware;

import com.opensymphony.xwork2.ActionSupport;

import jp.co.dnp.wallet.api.base.logic.BaseApiLogic;
import jp.co.dnp.wallet.api.core.code.ApiId;
import jp.co.dnp.wallet.api.core.code.MessageCode;
import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.dto.ApiError;
import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.core.logic.ILogicRes;
import jp.co.dnp.wallet.api.core.setting.ApplicationConfig;
import jp.co.dnp.wallet.api.core.utility.DateUtility;
import jp.co.dnp.wallet.api.core.utility.logger.ApplicationLogger;
import jp.co.dnp.wallet.api.logic.IApiLogic;
import jp.co.dnp.wallet.api.mizuho.service.core.reqparam.BaseServiceLogicReq;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.GetUseInfoLogic;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.LinkUseInfoLogic;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.ReleaseUseInfoLogic;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam.GetUseInfoLogicReq;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam.LinkUseInfoLogicReq;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam.ReleaseUseInfoLogicReq;

/**
 * オートデビットカードアクション
 */
public class WalletVirtualDebitApiAction extends ActionSupport
        implements ServletResponseAware {

    /**
     * シリアルバージョン
     */
    private static final long serialVersionUID = 1L;

    /**
     * エラーコード
     */
    private static final String ERR_CODE_004 = ApiId.API_ID_10000000.getId()
            + ProcResult.SYSTEM_ERROR.getCode() + "04";

    /**
     * エラーコード
     */
    public static final String ERR_CODE_005 = ApiId.API_ID_10000000.getId()
            + ProcResult.SYSTEM_ERROR.getCode() + "05";

    /**
     * LOGGER
     */
    private static final ApplicationLogger LOGGER = new ApplicationLogger(
            WalletVirtualDebitApiAction.class.getName());

    /**
     * HTTPレスポンス
     */
    // transient修飾子はfindbugs対応。HttpServletResponseの直列化は不要
    private transient HttpServletResponse response;

    @Override
    public final void setServletResponse(final HttpServletResponse response) {
        this.response = response;
    }

    /**
     * getServletResponse
     *
     * @return HttpServletResponse
     */
    public final HttpServletResponse getServletResponse() {
        return this.response;
    }

    /**
     * サービス登録処理を実行する。
     *
     * @return 実行結果
     */
    public final String linkUseInfo() {
        try {
            IApiLogic logic = (IApiLogic) new LinkUseInfoLogic();
            BaseServiceLogicReq param = (BaseServiceLogicReq) new LinkUseInfoLogicReq();
            String xml = executeLogic(ServletActionContext.getRequest(), logic,
                    param);
            sendResponse(xml);
        } catch (Throwable e) {
            try {
                LOGGER.fatal(new ApiError(ERR_CODE_004,
                        MessageCode.E_00000_008_002.getCode()), e);
                sendResponse(ApplicationConfig.getSystemErrorResponse());
            } catch (ApiException ae) {
                LOGGER.fatal(ERR_CODE_004, e.getMessage(), e);
            }
        } finally {
            try {
                // session終了
                HibernateManager.finishAll();
            } catch (Throwable t) {
                // なし
            }
        }
        return null;
    }

    /**
     * サービス解除処理を実行する。
     *
     * @return 実行結果
     */
    public final String releaseUseInfo() {
        try {
            IApiLogic logic = (IApiLogic) new ReleaseUseInfoLogic();
            BaseServiceLogicReq param = (BaseServiceLogicReq) new ReleaseUseInfoLogicReq();
            String xml = executeLogic(ServletActionContext.getRequest(), logic,
                    param);
            sendResponse(xml);
        } catch (Throwable e) {
            try {
                LOGGER.fatal(new ApiError(ERR_CODE_004,
                        MessageCode.E_00000_008_002.getCode()), e);
                sendResponse(ApplicationConfig.getSystemErrorResponse());
            } catch (ApiException ae) {
                LOGGER.fatal(ERR_CODE_004, e.getMessage(), e);
            }
        } finally {
            try {
                // session終了
                HibernateManager.finishAll();
            } catch (Throwable t) {
                // なし
            }
        }
        return null;
    }

    /**
     * サービス情報取得処理を実行する。
     *
     * @return 実行結果
     */
    public final String getUseInfo() {
        try {
            IApiLogic logic = (IApiLogic) new GetUseInfoLogic();
            BaseServiceLogicReq param = (BaseServiceLogicReq) new GetUseInfoLogicReq();
            String xml = executeLogic(ServletActionContext.getRequest(), logic,
                    param);
            sendResponse(xml);
        } catch (Throwable e) {
            try {
                LOGGER.fatal(new ApiError(ERR_CODE_004,
                        MessageCode.E_00000_008_002.getCode()), e);
                sendResponse(ApplicationConfig.getSystemErrorResponse());
            } catch (ApiException ae) {
                LOGGER.fatal(ERR_CODE_004, e.getMessage(), e);
            }
        } finally {
            try {
                // session終了
                HibernateManager.finishAll();
            } catch (Throwable t) {
                // なし
            }
        }
        return null;
    }

    /**
     * アクション共通処理を行う。戻り値はXML文字列
     *
     * @param request HTTPリクエスト
     * @param logic ビジネスロジック
     * @param param ビジネスロジックパラメータ
     * @return レスポンスXML
     */
    protected String executeLogic(final HttpServletRequest request,
            final IApiLogic logic, final BaseServiceLogicReq param) {
        ApplicationLogger logger = new ApplicationLogger(
                this.getClass().getName());

        // レスポンス用XML
        String xml = null;

        // 開始日時
        Timestamp startTime = DateUtility.getCurrentTime();

        // パラメータの解析を行う。
        try {

            param.setHttpReq(request);

            // 端末からのパラメータのログ出力を行う。
            logger.info(param.getStringDataForLog());

            // ビジネスロジック実行
            ILogicRes res = logic.execute(param);

            try {
                xml = res.getXMLResponse();
            } catch (ApiException e) {
                xml = ApplicationConfig.getSystemErrorResponse();
            } catch (Throwable t) {
                xml = ApplicationConfig.getSystemErrorResponse();
            }

            // ログ用XML（マスキング）
            String logXml = null;
            try {
                logXml = res.getStringDataForLog();
            } catch (ApiException e) {
                logXml = ApplicationConfig.getSystemErrorResponse();
            } catch (Throwable t) {
                logXml = ApplicationConfig.getSystemErrorResponse();
            }

            // ログ出力
            logger.info(logXml);
        } catch (ApiException e) {
            xml = ApplicationConfig.getSystemErrorResponse();
            logger.info(ApplicationConfig.getSystemErrorResponse());
        }

        // 終了日時
        Timestamp endTime = DateUtility.getCurrentTime();

        logger.info(((BaseApiLogic) logic).getSepIdForWalletApiLog() + "："
                + DateUtility.getExecuteTime(startTime, endTime));

        return xml;
    }

    /**
     * 返信電文を送信する。
     *
     * @param res レスポンス
     */
    private void sendResponse(final String res) {
        PrintWriter writer = null;

        try {
            try {
                // 電文送信
                StringBuilder sb = new StringBuilder(res);
                if (response == null) {
                    throw new Exception("response null");
                }
                response.setCharacterEncoding("UTF-8");
                writer = response.getWriter();
                writer.print(sb.toString());
            } finally {
                if (writer != null) {
                    writer.close();
                    writer = null;
                }
            }
        } catch (Throwable e) {
            try {
                LOGGER.fatal(new ApiError(ERR_CODE_005,
                        MessageCode.E_00000_008_001.getCode()), e);
            } catch (ApiException ae) {
                // Nothing to do...
            }
        }
    }
}
