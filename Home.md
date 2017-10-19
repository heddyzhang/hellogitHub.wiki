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