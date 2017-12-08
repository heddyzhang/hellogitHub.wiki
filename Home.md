package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.impl;

import java.util.Calendar;
import java.util.Date;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.ApplicationResource;
import jp.co.dnp.pssgw.payment.core.db.dao.common.CreditCardCompanyDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CenterDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CenterDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.HoldingCardDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.SecureAuthResultDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffiliatedCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CenterDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CenterDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.HoldingCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.KeepCardEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.SecureAuthResultEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.hibernate.SequenceAccessorUtils;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationConfig;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationProperty;
import jp.co.dnp.pssgw.payment.core.util.CardNoUtility;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.formatter.StringFormatter;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileExportStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CapFileStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CardStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CenterDealStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CenterDealType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CreditPaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealOperationType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealResultStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.Sequence;
import jp.co.dnp.pssgw.payment.gw.constants.enums.WebDealResultStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.WebDealStatus;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.PaymentLogicCreditCommons;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.PaymentLogicWebDealCredit;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseAuthory;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiResponseBase;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.ExecuteController;
import jp.co.dnp.pssgw.payment.gw.service.util.concurrent.Ticket;

import org.apache.commons.lang3.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.exception.ConstraintViolationException;

/**
 * <p>与信用共通クラス。</p>
 * 与信・与信後売上予約、3-D登録確認、3-D認証結果確認のベースクラス
 *
 * @author cC15672
 */
public abstract class PaymentLogicCreditAuthCommonCapsImpl extends PaymentLogicWebDealCredit {

    /**
     * 分割回数（一括、ボーナス一括、リボ払い）.
     */
    public static final String LUMP_INSTALL_COUNT = "1";

    /**
     * センター取引処理開始時間.
     */
    private long centerProcStart = 0L;

    /**
     * センター取引処理開始時間.
     */
    private long centerProcEnd = 0L;

    /**
     * 受付開始フラグ.
     */
    private boolean receiptStartFlg = false;

    /**
     * センター取引判定フラグ.
     */
    private boolean centerDealFlg = false;

    /**
     * 保持カード登録判定フラグ.
     */
    private boolean addCardFlg = false;

    /**
     * Coupon情報登録判定フラグ.
     */
    private boolean isAddCouponInfoFlg = false;

    /**
     * 注文番号.
     */
    private String lidM;

    /**
     * 伝票番号.
     */
    private String salesSlipNo;

    /**
     * 加盟店番号.
     */
    private String memberStoreNo;

    /**
     * カード会社.
     */
    private CreditCardCoEntity creditCardCoEntity;

    /**
     * 提携カード.
     */
    private AffiliatedCardEntity affiliatedCardEntity;

    /**
     * 加盟店契約会社コード.
     */
    private String recvCoCode;

    /**
     * 商品コード.
     */
    private String goods;

    /**
     * 支払区分.
     */
    private String payMode;

    /**
     * 分割回数.
     */
    private String installCount;

    /**
     * カード番号.
     */
    private String pan;

    /**
     * 有効期限(月).
     */
    private String cardExpiry1;

    /**
     * 有効期限(年).
     */
    private String cardExpiry2;

    /**
     * 3-D認証結果確認フラグ.
     */
    private boolean authResultFlg = false;

    /**
     * 非対面取引.
     */
    private WebDealEntity webDealEntity = null;

    /**
     * 非対面取引履歴.
     */
    private WebDealHistoryEntity webDealHistoryEntity = null;

    /**
     * 3-D ECI(決済GW変換処理後).
     * 3-D認証時のみ設定
     */
    private String eciType;

    /** ロガー。 */
    private PaymentLogger logger = PaymentLogger.getLogger(getClass());

    /**<p>コンストラクタ。</p>
     *
     * @param databaseSession DatabaseSession
     */
    public PaymentLogicCreditAuthCommonCapsImpl(DatabaseSession databaseSession) {
       super(databaseSession);
    }

    /**
     *  取引種別.
     *
     *  @param paymentRequest 決済共通リクエスト
     *  @return 取引種別
     */
    protected abstract int getDealType(PaymentRequest paymentRequest);

    /**
     *  取引操作種別.
     *
     *  @param paymentRequest 決済共通リクエスト
     *  @return 取引操作種別
     */
    protected abstract int getDealOperationType(PaymentRequest paymentRequest);

    /**
     *  操作種別.
     *
     *  @param paymentRequest 決済共通リクエスト
     *  @return 操作種別
     */
    protected abstract int getOperationType(PaymentRequest paymentRequest);

    /**
     *  非対面結果状態.
     *
     *  @param paymentRequest 決済共通リクエスト
     *  @return 非対面結果状態.
     */
    protected abstract int getWebDealStatus(PaymentRequest paymentRequest);

    /**
     *  接続モジュールタイムアウトエラー.
     *
     *  @return 接続モジュールタイムアウトエラー.
     */
    protected abstract String getTimeOutError();

    /**
     *  接続モジュール設定エラー.
     *
     *  @return 接続モジュール設定エラー.
     */
    protected abstract String getSettingError();

    /**<p>
     * システムエラーコードの取得。
     * </p>
     *
     * @return システムエラーコード
     */
    protected abstract String getSystemErrorCd();

    /**
     * 注文番号を取得する。
     *
     * @return 注文番号
     */
    public String getLidM() {
        return lidM;
    }

    /**
     * 伝票番号を取得する。
     *
     * @return 伝票番号
     */
    public String getSalesSlipNo() {
        return salesSlipNo;
    }

    /**
     * 加盟店番号.を取得します。
     * @return 加盟店番号.
     */
    public String getMemberStoreNo() {
        return memberStoreNo;
    }

    /**
     * 提携カード.を取得します。
     * @return 提携カード.
     */
    public AffiliatedCardEntity getAffiliatedCardEntity() {
        return affiliatedCardEntity;
    }

    /**
     * 加盟店契約会社コード.を取得します。
     * @return 加盟店契約会社コード.
     */
    public String getRecvCoCode() {
        return recvCoCode;
    }

    /**
     * カード番号.を取得します。
     * @return カード番号.
     */
    public String getPan() {
        return pan;
    }

    /**
     * 商品コード.を取得します。
     * @return 商品コード.
     */
    public String getGoods() {
        return goods;
    }

    /**
     * 支払区分.を取得します。
     * @return 支払区分.
     */
    public String getPayMode() {
        return payMode;
    }

    /**
     * 分割回数.を取得します。
     * @return 分割回数.
     */
    public String getInstallCount() {
        return installCount;
    }

    /**
     * 有効期限(月).を取得します。
     * @return 有効期限(月).
     */
    public String getCardExpiry1() {
        return cardExpiry1;
    }

    /**
     * 有効期限(年).を取得します。
     * @return 有効期限(年).
     */
    public String getCardExpiry2() {
        return cardExpiry2;
    }

    /**
     * カード会社を取得する。
     *
     * @return creditCardCoEntity
     */
    protected CreditCardCoEntity getCreditCardCoEntity() {
        return creditCardCoEntity;
    }

    /**
     * 非対面取引.を取得します。
     * @return 非対面取引.
     */
    public WebDealEntity getWebDealEntity() {
        return webDealEntity;
    }

    /**
     * 非対面取引履歴.を取得します。
     * @return 非対面取引履歴.
     */
    public WebDealHistoryEntity getWebDealHistoryEntity() {
        return webDealHistoryEntity;
    }

    /**
     * 3-D ECI(決済GW変換処理後)を設定する。
     *
     * @param eciType 3-D ECI(決済GW変換処理後)
     */
    public void setEciType(String eciType) {
        this.eciType = eciType;
    }

    /**
     * Coupon情報登録判定フラグを取得する。
     *
     * @author cC20040
     *
     * @return isAddCouponInfoFlg
     */
    public boolean isAddCouponInfoFlg() {
        return isAddCouponInfoFlg;
    }

    /**
     * Coupon情報登録判定フラグを設定する。
     *
     * @author cC20040
     *
     * @param isAddCouponInfoFlg Coupon情報登録判定フラグ
     */
    public void setAddCouponInfoFlg(boolean isAddCouponInfoFlg) {
        this.isAddCouponInfoFlg = isAddCouponInfoFlg;
    }

    /**
     * <p>
     * 決済共通レスポンス情報（レスポンスの空文字初期化）の設定。
     * お預かりカード情報については対応企業の場合呼び出す
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected void initPaymentResponseEmptyForCardInfo(PaymentResponse paymentResponse) {
        // 決済共通レスポンスに空文字を設定
        // OrderLine互換で、「項目名=」のみ返却する必要がある。
        // カードID
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDID, StringUtils.EMPTY);
        // カードホルダーID
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDHOLDERID, StringUtils.EMPTY);
        // カード番号（一部）
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_MASKEDPAN, StringUtils.EMPTY);
        // 有効期限（月）
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDEXPIRY1, StringUtils.EMPTY);
        // 有効期限（年）
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDEXPIRY2, StringUtils.EMPTY);
        // カード状態
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDSTATUS, StringUtils.EMPTY);
    }

    /**<p>
     * 取引実行。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentRsponse 決済共通レスポンス
     * @param keepCardEntity お預かりカード情報
     * @param mpiResponseBase MPIレスポンス
     * @param commId 通信ID
     * @param errCdWarningCount 与信エラー回数警告値超過エラーコード
     * @param errCdUnavailableCount 与信エラー回数制限値超過エラーコード
     * @return 3-D認証結果確認結果
     * @throws PaymentException エラー
     */
    protected CapsResponseAuthory execDirectAuth(PaymentRequest paymentRequest, PaymentResponse paymentRsponse,
        KeepCardEntity keepCardEntity, MpiResponseBase mpiResponseBase, long commId,
        String errCdWarningCount, String errCdUnavailableCount) throws PaymentException {

        CapsRequestAuthory capsRequestAuthory = null;
        CapsResponseAuthory capsResponseAuthory = null;

        // コネクション管理:同時実行権限の取得
        // 同時実行処理権限を取得
        ExecuteController cec = ApplicationResource.getInstance().getCapsExecuteController();
        Ticket ticket = cec.newTicket(getClientCompanyUid());
        // コネクション管理のチェック
        if (ticket == null) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLB02001);
        }

        try {

            // 取引情報のロックと状態チェック
            this.webDealEntity = lockWebDeal(paymentRequest, true);
            // ロックが取れなかった場合、再実行
            if (this.webDealEntity == null) {
                this.webDealEntity = lockWebDeal(paymentRequest, false);
            }

            String errorCode = null;
            try {
                // レスポンス共通項目設定
                setCommonResponse(paymentRsponse);

                //Coupon情報登録判定フラグをレスポンスに設定する。
                setAddCouponInfoFlg(true);

                // 次操作実行可能チェック
                checkOperationPossible(this.webDealEntity);

                // 受付処理を実行
                authEntry(paymentRequest, keepCardEntity);

                // 接続モジュールタイムアウトエラー、接続モジュールエラーをリストに登録する
                String[] errCodeList = {getTimeOutError(), getSettingError()};

                // 与信処理を実行
                capsRequestAuthory = createCapsRequestAuthory(paymentRequest);

                // センター取引処理開始時間の計測（開始）
                centerProcStart = System.currentTimeMillis();
                capsResponseAuthory = executeAuthory(capsRequestAuthory,
                    errCodeList);

                // 伝票番号を取得
                salesSlipNo = Long.toString(SequenceAccessorUtils.getLongNextSequence(getTenantSession(),
                    Sequence.SALES_SLIP_NO));

                // 0埋め
                salesSlipNo = StringUtils.leftPad(salesSlipNo, 5, "0");

                // 注文番号を設定
                lidM = createLibM();
            } catch (PaymentException pe) {
                logger.log(pe.getErrorCode(), pe);
                errorCode = pe.getErrorCode();
                throw pe;
            } catch (HibernateException he) {
                logger.log(getDbErrorCd(), he);
                errorCode = getDbErrorCd();
                throw new PaymentException(errorCode, he);
            } catch (Throwable t) {
                logger.log(getSystemErrorCd(), t);
                errorCode = getSystemErrorCd();
                throw new PaymentException(errorCode, t);
            } finally {
                if (errorCode != null) {
                    // 非対面取引・センター取引の登録
                    // センター取引処理開始時間の計測（終了）
                    centerProcEnd = System.currentTimeMillis();
                    insertDealAndDealHistoryError(this.webDealEntity, capsRequestAuthory, capsResponseAuthory,
                        paymentRequest, keepCardEntity, mpiResponseBase, errorCode,
                        errCdWarningCount, errCdUnavailableCount);
                }
            }

            if (capsResponseAuthory.isSuccess()) {

                // 非対面取引・センター取引の登録
                // センター取引処理開始時間の計測（終了）
                centerProcEnd = System.currentTimeMillis();
                insertDealAndDealHistory(this.webDealEntity, capsRequestAuthory,
                    capsResponseAuthory, paymentRequest, keepCardEntity, mpiResponseBase);

            } else {
                // 非対面取引・センター取引の登録
                // センター取引処理開始時間の計測（終了）
                centerProcEnd = System.currentTimeMillis();
                insertDealAndDealHistoryError(this.webDealEntity, capsRequestAuthory, capsResponseAuthory,
                    paymentRequest, keepCardEntity, mpiResponseBase, capsResponseAuthory.getResponseCode(),
                    errCdWarningCount, errCdUnavailableCount);
            }


        } finally {
            // 同時実行処理権限を解放
            cec.releaseTicket(ticket);
        }

        return capsResponseAuthory;
    }

    /**<p>決済共通リクエスト.売上予約日が、
     * {非対面取引}.{保持カード.登録日時}or現在日時
     *  + [D-301で取得した{非対面店舗設定.カード番号保持期間}] を超過するかチェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param WebDealEntity 非対面取引
     * @throws PaymentException チェックエラー
     */
    private void checkReservedSalesDate(PaymentRequest paymentRequest,
        WebDealEntity webDealEntity) throws PaymentException {

        // カード番号保持期間がnullの場合、または0の場合は売上予約日チェックは行わない
        if (getWebStoreSettingEntity().getCardNoKeepTerm() == null
            || getWebStoreSettingEntity().getCardNoKeepTerm() == 0) {
            return;
        }

        // 売上
        String strReservedSalesDate = paymentRequest.getValue(PaymentRequest.Keys.Credit.RESERVEDSALESDATE);
        if (PaymentValidators.NOT_EMPTY.validate(strReservedSalesDate)) {
            Date reservedSalesDate = DateUtility.convertYYYYMMDDToDate(strReservedSalesDate);

            // カレンダークラスのインスタンスを取得
            Calendar cal = Calendar.getInstance();

            // 登録日時を設定
            if (webDealEntity != null && webDealEntity.getHoldingCardEntity() != null) {
                cal.setTime(webDealEntity.getHoldingCardEntity().getRegisteredDate());
            } else {
                cal.setTime(new Date());
            }
            // カード番号保持期間加算
            cal.add(Calendar.DATE, getWebStoreSettingEntity().getCardNoKeepTerm());

            // <決済共通リクエスト.売上予約日>が、{非対面取引}.{保持カード.登録日時}or現在日時 + [D-301で取得した{非対面店舗設定.カード番号保持期間}] を超過する場合
            if (reservedSalesDate.compareTo(DateUtility.getCurrentDay()) < 0    // 売上予約日が当日より前
                || 0 < reservedSalesDate.compareTo(cal.getTime())) {            // 売上予約日が売上予約可能日数より後
                throw new PaymentException(PaymentErrorCode.Credit.ERR_WEB_AUTH_OVER_CARD_NO_KEEP_TERM);
            }
        }

    }

    /**
     * <p>
     * 非対面取引履歴の更新と非対面取引履歴の挿入。
     * </p>
     *
     * @param entity 非対面取引エンティティ
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentRequest 決済共通リクエスト
     * @param keepCardEntity お預かりカード情報
     * @param mpiResponseBase MPIレスポンス
     * @param errorCd エラーコード
     * @param errCdWarningCount 与信エラー回数警告値超過エラーコード
     * @param errCdUnavailableCount 与信エラー回数制限値超過エラーコード
     * @throws PaymentException 決済サービス例外
     */
    protected void insertDealAndDealHistoryError(WebDealEntity entity,
        CapsRequestAuthory capsRequestAuthory,
        CapsResponseAuthory capsResponseAuthory,
        PaymentRequest paymentRequest,
        KeepCardEntity keepCardEntity,
        MpiResponseBase mpiResponseBase,
        String errorCd,
        String errCdWarningCount,
        String errCdUnavailableCount) throws PaymentException {

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        WebDealDao webDealDao = new WebDealDao(getTenantSession());

        try {
            // トランザクションの開始
            beginTenantTransaction();

            WebDealEntity webDealEntityLock =
                webDealDao.getAndLock(WebDealEntity.class, entity.getWebDealUid());

            // 非対面取引

            Date captureReserveDay = null;

            // 受付処理より前のエラーでは更新しない
            if (receiptStartFlg) {
                if (!authResultFlg) {
                    // 売上日
                    if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
                        == getDealOperationType(paymentRequest)) {
                        webDealEntityLock.setCaptureDay(now);
                    }

                    // 売上予約日の取得
                    String reservedSalesDate = paymentRequest.getValue(PaymentRequest.Keys.Credit.RESERVEDSALESDATE);
                    if (PaymentValidators.NOT_EMPTY.validate(reservedSalesDate)) {
                        if (PaymentValidators.Credit.RESERVEDSALESDATE.validate(reservedSalesDate)) {
                            captureReserveDay = DateUtility.convertYYYYMMDDToDate(reservedSalesDate);
                        }
                    }

                    // 売上予約日
                    if (DealOperationType.RECEIPT_AUTH.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.RECEIPT_AUTH_CAPTURE_RESERVE.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH_CAPTURE_RESERVE.getUid()
                        == getDealOperationType(paymentRequest)) {
                        webDealEntityLock.setCapReserveDay(captureReserveDay);
                    }
                    // オプション1
                    webDealEntityLock.setOption1(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                        PaymentRequest.Keys.Credit.OPTION1), PaymentValidators.Credit.OPTION1));
                    // オプション2
                    webDealEntityLock.setOption2(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                        PaymentRequest.Keys.Credit.OPTION2), PaymentValidators.Credit.OPTION2));
                    // オプション3
                    webDealEntityLock.setOption3(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                        PaymentRequest.Keys.Credit.OPTION3), PaymentValidators.Credit.OPTION3));
                    if (capsRequestAuthory != null) {
                        // POSデータコード
                        webDealEntityLock.setPosDataCd(capsRequestAuthory.getPosDataCode());
                        // 加盟店業種コード
                        webDealEntityLock.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
                        // 加盟店会社コード
                        webDealEntityLock.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
                        // 加盟店契約会社コード
                        webDealEntityLock.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
                    } else {
                        // 加盟店契約会社コード
                        webDealEntityLock.setMemberStoreCoCd(DBUtility.getSafeStringOfNull(recvCoCode,
                            PaymentValidators.Credit.RECVCOCODE));
                    }

                    if (capsResponseAuthory != null) {
                        // 最終承認番号
                        webDealEntityLock.setLastAuthorizationNo(capsResponseAuthory.getApproveCode());
                    }

                    // 与信取引制限回数
                    ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
                    String unavailableCountKey = ApplicationProperty.PSSGW_CORE_CREDIT_DEAL_AUTH_UNAVAILABLECOUNT;
                    int unavailableCount = appProperty.getIntValue(unavailableCountKey);
                    if (unavailableCount <= webDealEntityLock.getErrorCount()) {
                        webDealEntityLock.setOperationPossibleFlg(false);
                    }

                    // 分割回数
                    webDealEntityLock.setInstallmentCount(DBUtility.getSafeInteger(installCount,
                        PaymentValidators.Credit.INSTALLCOUNT));
                    // 商品コード
                    webDealEntityLock.setItemCd(DBUtility.getSafeStringOfNull(goods,
                        PaymentValidators.Credit.GOODS));
                    // カード番号マスク
                    webDealEntityLock.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(
                        getSafePan(pan)));
                    // カード番号下4桁
                    webDealEntityLock.setCardNoLast4digits(CardNoUtility.getLast4digits(
                        getSafePan(pan)));
                    // 有効期限（月）
                    webDealEntityLock.setExpirationDateMonth(DBUtility.getSafeStringOfNull(
                        cardExpiry1, PaymentValidators.Credit.CARDEXPIRY1));
                    // 有効期限（年）
                    webDealEntityLock.setExpirationDateYear(DBUtility.getSafeStringOfNull(
                        cardExpiry2, PaymentValidators.Credit.CARDEXPIRY2));
                    // 支払区分
                    webDealEntityLock.setCreditPaymentTypeUid(getSafePaymode(payMode));
                    // POSレシート番号
                    webDealEntityLock.setPosReceiptNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                        PaymentRequest.Keys.Credit.POSRECEIPTNO), PaymentValidators.Credit.POSRECEIPTNO));
                    // 決済連動ユニーク番号
                    if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
                        webDealEntityLock.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                            PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                            PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO));
                    }

                }
                // 取引金額
                webDealEntityLock.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                    PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
                // エラー回数
                webDealEntityLock.setErrorCount(webDealEntityLock.getErrorCount() + 1);
            }
            // 非対面取引状態
            webDealEntityLock.setWebDealStatusUid(WebDealStatus.RECEIPT.getUid());
            // 最終伝票番号
            webDealEntityLock.setLastPaymentNo(salesSlipNo);
            // 最終注文番号
            webDealEntityLock.setLastOrderNo(lidM);
            // 最終結果コード
            webDealEntityLock.setLastResultCd(errorCd);
            // 最終取引更新日時
            webDealEntityLock.setLastDealModifiedDate(now);
            // ロックフラグ
            webDealEntityLock.setLockFlg(false);
            // 結果種別
            webDealEntityLock.setResultType(false);
            // 最終更新日時
            webDealEntityLock.setLastModifiedDate(now);
            // 非対面取引結果状態
            webDealEntityLock.setWebDealResultStatusUid(DealResultStatus.ERROR.getUid());
            // 操作種別
            webDealEntityLock.setOperateTypeUid(getOperationType(paymentRequest));
            // 更新日時
            webDealEntityLock.setModifiedDate(now);
            // 更新ユーザUID
            webDealEntityLock.setModifyUserEntity(getClientCompanyUser());
            webDealDao.update(webDealEntityLock);

            // システム日付を取得
            now = DateUtility.getCurrentDate();
            // 非対面取引履歴
            WebDealHistoryDao webDealHistoryDao = new WebDealHistoryDao(getTenantSession());
            WebDealHistoryEntity webDealHistoryEntity = new WebDealHistoryEntity();
            // 取引金額
            webDealHistoryEntity.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
            // カード番号（マスク）
            webDealHistoryEntity.setCardNoMask(webDealEntityLock.getCardNoMask());
            // カード番号（下4桁）
            webDealHistoryEntity.setCardNoLast4digits(webDealEntityLock.getCardNoLast4digits());
            // 有効期限（月）
            webDealHistoryEntity.setExpirationDateMonth(webDealEntityLock.getExpirationDateMonth());
            // 有効期限（年）
            webDealHistoryEntity.setExpirationDateYear(webDealEntityLock.getExpirationDateYear());
            if (capsRequestAuthory != null) {
                // 端末処理通番
                webDealHistoryEntity.setTerminalSerialNo(CapsRequestAuthory.getTerminalSerialNo(
                    capsRequestAuthory.getLocalUsedResrvArea()));
            }

            if (receiptStartFlg) {
                if (!authResultFlg) {
                    // 売上日
                    if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
                        == getDealOperationType(paymentRequest)) {
                        webDealHistoryEntity.setCaptureDay(now);
                    }
                    // 売上予約日
                    if (DealOperationType.RECEIPT_AUTH.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.RECEIPT_AUTH_CAPTURE_RESERVE.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH.getUid()
                        == getDealOperationType(paymentRequest)
                        || DealOperationType.AUTH_CAPTURE_RESERVE.getUid()
                        == getDealOperationType(paymentRequest)) {
                        webDealHistoryEntity.setCaptureReserveDay(captureReserveDay);
                    }
                }
            }

            // 結果コード
            webDealHistoryEntity.setResultCd(errorCd);
            // 取引更新日時
            webDealHistoryEntity.setDealModifiedDate(now);
            // 処理時間(msec)
            webDealHistoryEntity.setProcessTime(getProcessTime());
            // 結果種別
            webDealHistoryEntity.setResultType(false);
            // 非対面取引UID
            webDealHistoryEntity.setWebDealEntity(webDealEntityLock);
            // 操作種別
            webDealHistoryEntity.setOperateTypeUid(getOperationType(paymentRequest));
            // 取引種別
            webDealHistoryEntity.setDealTypeUid(getDealType(paymentRequest));
            // 非対面取引結果状態UID
            webDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
            // 取引操作種別
            webDealHistoryEntity.setDealOperationTypeUid(getDealOperationType(paymentRequest));
            // 登録ユーザUID
            webDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
            // 登録日時
            webDealHistoryEntity.setRegisteredDate(now);
            // ECI
            webDealHistoryEntity.setEci(eciType);
            // 3-D認証有の場合のみ以下の項目も登録
            if (mpiResponseBase != null) {
                // 3Dセキュア認証結果－VERes
                webDealHistoryEntity.setVeres(mpiResponseBase.getAuthAvailable());
                // 3Dセキュア認証結果－PARes
                webDealHistoryEntity.setPares(mpiResponseBase.getAuthResult());
            }
            webDealHistoryDao.insert(webDealHistoryEntity);
            this.webDealHistoryEntity = webDealHistoryEntity;

            // カード情報の更新
            if (addCardFlg) {
                insertOrUpdateHoldingCard(entity, keepCardEntity);
            }

            // センター取引履歴の登録
            if (centerDealFlg) {
                insertCenterAndCenterHistoryError(entity,
                    webDealHistoryEntity,
                    capsRequestAuthory,
                    capsResponseAuthory,
                    paymentRequest,
                    mpiResponseBase,
                    errorCd);
            }

            commitTenantTransaction();

            if (centerDealFlg) {
                writeLogOverAuthErrorCount(true, webDealEntityLock,
                    errCdWarningCount,
                    errCdUnavailableCount);
            }

        } finally {
            rollbackTenantTransaction();
        }

    }


    /**
     * <p>
     * 非対面取引履歴の更新と非対面取引履歴の挿入。
     * </p>
     *
     * @param entity 非対面取引
     * @param webDealHistoryEntity 非対面取引履歴
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentRequest 決済共通リクエスト
     * @param mpiResponseBase MPIレスポンス
     * @param errorCd エラーコード
     * @throws PaymentException 決済サービス例外
     */
    protected void insertCenterAndCenterHistoryError(WebDealEntity entity,
        WebDealHistoryEntity webDealHistoryEntity,
        CapsRequestAuthory capsRequestAuthory,
        CapsResponseAuthory capsResponseAuthory,
        PaymentRequest paymentRequest,
        MpiResponseBase mpiResponseBase,
        String errorCd) throws PaymentException {

        CenterDealDao centerDealDao = new CenterDealDao(getTenantSession());
        CenterDealHistoryDao centerDealHistoryDao = new CenterDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        SecureAuthResultEntity secureAuthResultEntity = null;
        if (mpiResponseBase != null) {
            // 3-Dセキュアのインサート、センター取引にＵＩＤも
            SecureAuthResultDao secureAuthResultDao = new SecureAuthResultDao(getTenantSession());
            secureAuthResultEntity = new SecureAuthResultEntity();
            // 3D Message Version
            secureAuthResultEntity.setMessageVersion(mpiResponseBase.getMsgVersionNo());
            // 3D Transaction ID
            secureAuthResultEntity.setTransactionId(mpiResponseBase.getTransactionId());
            // 3D Transaction Status
            secureAuthResultEntity.setTransactionStatus(mpiResponseBase.getAuthResult());
            // 3D CAVV Algorithm
            secureAuthResultEntity.setCavvAlgorithm(mpiResponseBase.getCavva());
            // 3D CAVV
            secureAuthResultEntity.setCavv(mpiResponseBase.getCavv());
            // 3D ECI
            secureAuthResultEntity.setEci(mpiResponseBase.getEci());
            // 登録日時
            secureAuthResultEntity.setRegisteredDate(now);
            // 登録ユーザ
            secureAuthResultEntity.setRegisterUserEntity(getClientCompanyUser());
            secureAuthResultDao.insert(secureAuthResultEntity);
        }

        // システム日付を取得
        now = DateUtility.getCurrentDate();
        // センタ取引の更新
        CenterDealEntity centerDealEntity = new CenterDealEntity();

        if (capsRequestAuthory != null) {
            // 加盟店契約会社コード
            centerDealEntity.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
        }

        // 最終結果コード
        centerDealEntity.setLastErrorCd(errorCd);
        // 伝票番号
        centerDealEntity.setPaymentNo(salesSlipNo);
        // 注文番号
        centerDealEntity.setOrderNo(lidM);
        // 加盟店名
        centerDealEntity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名カナ
        centerDealEntity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 商品コード
        centerDealEntity.setItemCd(DBUtility.getSafeStringOfNull(goods, PaymentValidators.Credit.GOODS));
        // 分割回数
        centerDealEntity.setInstallmentCount(Integer.parseInt(installCount));
        // 非対面取引
        centerDealEntity.setWebDealEntity(entity);
        // センター取引種別
        centerDealEntity.setCenterDealTypeUid(CenterDealType.AUTH.getUid());
        // センター取引状態
        centerDealEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
        // 非対面取引結果状態
        centerDealEntity.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
        // 支払区分
        centerDealEntity.setCreditPaymentTypeUid(getSafePaymode(payMode));
        // カード会社
        centerDealEntity.setCreditCardCoEntity(creditCardCoEntity);
        // 登録日時
        centerDealEntity.setRegisteredDate(now);
        // 登録ユーザ
        centerDealEntity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        centerDealEntity.setModifiedDate(now);
        // 更新ユーザ
        centerDealEntity.setModifyUserEntity(getClientCompanyUser());
        // 3Dセキュア認証結果
        centerDealEntity.setSecureAuthResultEntity(secureAuthResultEntity);
        centerDealDao.insert(centerDealEntity);

        // システム日付を取得
        now = DateUtility.getCurrentDate();

        // 管理サイト呼び出しの際は受付レコードは登録しない
        if (PaymentConst.Common.USER_EXTERNAL.equals(getClientCompanyUser().getUserId())) {

            // 取引履歴（受付）の挿入
            CenterDealHistoryEntity centerDealHistoryEntity = new CenterDealHistoryEntity();
            // 加盟店契約会社コード
            centerDealHistoryEntity.setMemberStoreCoCd(recvCoCode);
            // 取引金額（要求）
            centerDealHistoryEntity.setDealAmountRequest(DBUtility.getSafeInteger(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));

            // 商品コード
            centerDealHistoryEntity.setItemCd(DBUtility.getSafeStringOfNull(goods, PaymentValidators.Credit.GOODS));
            // 加盟店業種コード
            centerDealHistoryEntity.setMemberStoreCategoryCd(getStoreEntity().getMemberStoreCategoryCd());
            // 加盟店会社コード
            centerDealHistoryEntity.setMemberStoreCompanyCd(getStoreEntity().getMemberStoreCompanyCd());
            // 加盟店端末番号
            centerDealHistoryEntity.setMemberStoreTerminalNo(getCreditTerminalEntity().getCompanyTerminalId());
            // 加盟店番号
            centerDealHistoryEntity.setMemberStoreNo(memberStoreNo);
            // 非対面取引履歴
            centerDealHistoryEntity.setWebDealHistoryEntity(webDealHistoryEntity);
            // センター取引
            centerDealHistoryEntity.setCenterDealEntity(centerDealEntity);
            // センター取引種別
            centerDealHistoryEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
            // 非対面取引結果状態
            centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
            // センター取引状態
            centerDealHistoryEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
            // 売上ファイル状態
            centerDealHistoryEntity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
            // 売上ファイル送信状態
            centerDealHistoryEntity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
            // 支払区分
            centerDealHistoryEntity.setCreditPaymentTypeUid(getSafePaymode(payMode));
            // 処理時間
            centerDealHistoryEntity.setProcessTime(0L);
            // 登録日時
            centerDealHistoryEntity.setRegisteredDate(now);
            // 登録ユーザ
            centerDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
            // 更新日時
            centerDealHistoryEntity.setModifiedDate(now);
            // 更新ユーザ
            centerDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());
            centerDealHistoryDao.insert(centerDealHistoryEntity);

        }
        // 取引履歴（与信）の挿入
        CenterDealHistoryEntity centerDealHistoryEntityAuth = new CenterDealHistoryEntity();
        // システム日付を取得
        now = DateUtility.getCurrentDate();

        // 取引金額（要求）
        centerDealHistoryEntityAuth.setDealAmountRequest(DBUtility.getSafeInteger(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
        if (capsRequestAuthory != null) {
            // 加盟店契約会社コード
            centerDealHistoryEntityAuth.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
            // プロセシングコード
            centerDealHistoryEntityAuth.setProcessingCd(capsRequestAuthory.getProcessingCode());
            // 取引金額（要求）
            centerDealHistoryEntityAuth.setDealAmountRequest(StringFormatter.toInteger(capsRequestAuthory.getAmount()));
            // 現地取引日時
            centerDealHistoryEntityAuth.setLocalDealDate(
                DateUtility.convertYYMMDDHHMMSSToDate(capsRequestAuthory.getLocalTrdDate()));
            // 商品コード
            centerDealHistoryEntityAuth.setItemCd(capsRequestAuthory.getCmdtCode());
            // POSデータコード
            centerDealHistoryEntityAuth.setPosDataCd(capsRequestAuthory.getPosDataCode());
            // 加盟店業種コード
            centerDealHistoryEntityAuth.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
            // 加盟店会社コード
            centerDealHistoryEntityAuth.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
            // 加盟店端末番号
            centerDealHistoryEntityAuth.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
            // 加盟店番号
            centerDealHistoryEntityAuth.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
            // 国内使用予約域－端末識別番号
            centerDealHistoryEntityAuth.setTerminalIdNo(
                CapsRequestAuthory.getTerminalIdNo(capsRequestAuthory.getLocalUsedResrvArea()));
            // 国内使用予約域－端末処理通番
            centerDealHistoryEntityAuth.setTerminalSerialNo(
                CapsRequestAuthory.getTerminalSerialNo(capsRequestAuthory.getLocalUsedResrvArea()));

            if (mpiResponseBase != null) {
                // カードネット拡張使用域－MVN（A03）
                centerDealHistoryEntityAuth.setCardnetMvnA03(
                    CapsRequestAuthory.getCardnetMvnA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
                // カードネット拡張使用域－TI（A03）
                centerDealHistoryEntityAuth.setCardnetTiA03(
                    CapsRequestAuthory.getCardnetTiA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
                // カードネット拡張使用域－TS（A03）
                centerDealHistoryEntityAuth.setCardnetTsA03(
                    CapsRequestAuthory.getCardnetTsA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
                // カードネット拡張使用域－CAVVA（A03）
                centerDealHistoryEntityAuth.setCardnetCavvaA03(
                    CapsRequestAuthory.getCardnetCavvaA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
                // カードネット拡張使用域－CAVV（A03）
                centerDealHistoryEntityAuth.setCardnetCavvA03(
                    CapsRequestAuthory.getCardnetCavvA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
                // カードネット拡張使用域－ECI（A03）
                centerDealHistoryEntityAuth.setCardnetEciA03(
                    CapsRequestAuthory.getCardnetEciA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            }

        }

        if (capsResponseAuthory != null) {
            // レスポンスコード
            centerDealHistoryEntityAuth.setResponseCd(capsResponseAuthory.getResponseCode());
            // アクションコード
            centerDealHistoryEntityAuth.setActionCd(StringFormatter.toInteger(capsResponseAuthory.getActionCode()));
            // 取引金額（応答）
            centerDealHistoryEntityAuth.setDealAmountResponse(
                StringFormatter.toInteger(capsResponseAuthory.getAmount()));
            // システムトレースオーディットナンバ
            centerDealHistoryEntityAuth.setSystemTraceAuditNumber(capsResponseAuthory.getSta());
            // 精査日
            centerDealHistoryEntityAuth.setCheckDay(
                DateUtility.convertYYMMDDToDate(capsResponseAuthory.getScrtDate()));
            // リトリーバルリファレンスナンバ
            centerDealHistoryEntityAuth.setRetrievalRefNumber(capsResponseAuthory.getRtRefNo());
            // 承認コード
            centerDealHistoryEntityAuth.setAuthorizationCd(capsResponseAuthory.getApproveCode());
            // 個社使用予約域
            centerDealHistoryEntityAuth.setCompanyUseReserveArea(capsResponseAuthory.getComUsedResrvArea());
            // エラーコード
            centerDealHistoryEntityAuth.setErrorCd(capsResponseAuthory.getResponseCode());
        }
        // 注文番号
        centerDealHistoryEntityAuth.setOrderNo(lidM);
        // 取引結果種別
        centerDealHistoryEntityAuth.setDealResultType(false);
        // 処理時間(msec)
        centerDealHistoryEntityAuth.setProcessTime(centerProcEnd - centerProcStart);
        // 非対面取引履歴
        centerDealHistoryEntityAuth.setWebDealHistoryEntity(webDealHistoryEntity);
        // センタ取引
        centerDealHistoryEntityAuth.setCenterDealEntity(centerDealEntity);
        // センター取引種別
        centerDealHistoryEntityAuth.setCenterDealTypeUid(CenterDealType.AUTH.getUid());
        // 非対面取引結果状態
        centerDealHistoryEntityAuth.setWebDealResultStatusUid(WebDealResultStatus.ERROR.getUid());
        // センター取引状態
        centerDealHistoryEntityAuth.setCenterDealStatusUid(CenterDealStatus.AUTH.getUid());
        // 売上ファイル状態
        centerDealHistoryEntityAuth.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態
        centerDealHistoryEntityAuth.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        centerDealHistoryEntityAuth.setCreditPaymentTypeUid(getSafePaymode(payMode));
        // 登録日時
        centerDealHistoryEntityAuth.setRegisteredDate(now);
        // 登録ユーザ
        centerDealHistoryEntityAuth.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        centerDealHistoryEntityAuth.setModifiedDate(now);
        // 更新ユーザ
        centerDealHistoryEntityAuth.setModifyUserEntity(getClientCompanyUser());

        centerDealHistoryDao.insert(centerDealHistoryEntityAuth);

    }

    /**
     * <p>
     * 非対面取引履歴の更新と非対面取引履歴の挿入。
     * </p>
     *
     * @param entity 非対面取引
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentRequest 決済共通リクエスト
     * @param keepCardEntity お預かりカード情報
     * @param mpiResponseBase MPIレスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected void insertDealAndDealHistory(WebDealEntity entity,
        CapsRequestAuthory capsRequestAuthory,
        CapsResponseAuthory capsResponseAuthory,
        PaymentRequest paymentRequest,
        KeepCardEntity keepCardEntity,
        MpiResponseBase mpiResponseBase) throws PaymentException {

        WebDealDao webDealDao = new WebDealDao(getTenantSession());
        WebDealHistoryDao webDealHistoryDao = new WebDealHistoryDao(getTenantSession());
        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        try {
            // トランザクションの開始
            beginTenantTransaction();

            // 売上予約日の取得
            Date captureReserveDay = null;
            String reservedSalesDate = paymentRequest.getValue(PaymentRequest.Keys.Credit.RESERVEDSALESDATE);
            if (PaymentValidators.NOT_EMPTY.validate(reservedSalesDate)) {
                if (PaymentValidators.Credit.RESERVEDSALESDATE.validate(reservedSalesDate)) {
                    captureReserveDay = DateUtility.convertYYYYMMDDToDate(reservedSalesDate);
                }
            }

            // 非対面取引の更新
            // 取引金額
            entity.setDealAmount(DBUtility.getSafeInteger(paymentRequest.getValue(
                PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
            // 分割回数
            entity.setInstallmentCount(Integer.parseInt(installCount));

            //3-D認証結果確認時には更新しない
            if (!authResultFlg) {
                // オプション1
                entity.setOption1(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                    PaymentRequest.Keys.Credit.OPTION1), PaymentValidators.Credit.OPTION1));
                // オプション2
                entity.setOption2(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                    PaymentRequest.Keys.Credit.OPTION2), PaymentValidators.Credit.OPTION2));
                // オプション3
                entity.setOption3(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                    PaymentRequest.Keys.Credit.OPTION3), PaymentValidators.Credit.OPTION3));
                // POSレシート番号
                entity.setPosReceiptNo(DBUtility.getSafeStringOfNull(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                    PaymentValidators.Credit.POSRECEIPTNO));
                // 決済連動ユニーク番号
                if (getClientCompanyEntity().isPaymentLinkUseFlg()) {
                    entity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(paymentRequest.getValue(
                        PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                        PaymentValidators.Credit.SETTLEMENTINTERLOCKINGUNIQUENO));
                }
            }

            // 加盟店番号
            entity.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
            // 提携カードフラグ
            if (affiliatedCardEntity == null) {
                entity.setAffiliatedCardFlg(false);
            } else {
                entity.setAffiliatedCardFlg(true);
            }
            if (creditCardCoEntity != null) {
                // カード会社UID
                entity.setCreditCardCoEntity(creditCardCoEntity);
                // カード会社名称
                entity.setCreditCardCoName(creditCardCoEntity.getCreditCardCoName());
            }
            if (affiliatedCardEntity != null) {
                // 提携カードUID
                entity.setAffiliatedCardEntity(affiliatedCardEntity);
                // 提携カード名
                entity.setAffiliatedCardName(affiliatedCardEntity.getAffiliatedCardName());
            }

            // 売上日
            if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
                == getDealOperationType(paymentRequest)) {
                entity.setCaptureDay(now);
            }
            // 売上予約日
            if (DealOperationType.RECEIPT_AUTH.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.RECEIPT_AUTH_CAPTURE_RESERVE.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH_CAPTURE_RESERVE.getUid()
                == getDealOperationType(paymentRequest)) {
                entity.setCapReserveDay(captureReserveDay);
            }

            // 加盟店契約会社コード
            entity.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
            // 商品コード
            entity.setItemCd(capsRequestAuthory.getCmdtCode());
            // POSデータコード
            entity.setPosDataCd(capsRequestAuthory.getPosDataCode());
            // 加盟店業種コード
            entity.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
            // 加盟店会社コード
            entity.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
            // 加盟店端末番号
            entity.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
            // 最終伝票番号
            entity.setLastPaymentNo(salesSlipNo);
            // 最終注文番号
            entity.setLastOrderNo(lidM);
            // 最終承認番号
            entity.setLastAuthorizationNo(capsResponseAuthory.getApproveCode());
            // 最終結果コード
            entity.setLastResultCd(PaymentErrorCode.Credit.OL_SUCCESS);
            // 最終取引更新日時
            entity.setLastDealModifiedDate(now);
            // 与信成功日
            entity.setAuthSuccessDay(now);
            // ロックフラグ
            entity.setLockFlg(false);
            // 結果種別
            entity.setResultType(true);
            // 店舗ID
            entity.setStoreId(getStoreEntity().getStoreId());
            // 最終更新日時
            entity.setLastModifiedDate(now);
            // カード番号マスク
            entity.setCardNoMask(CardNoUtility.maskWithoutFirst6Last4(
                getSafePan(pan)));
            // カード番号下4桁
            entity.setCardNoLast4digits(CardNoUtility.getLast4digits(
                getSafePan(pan)));
            // 有効期限（月）
            entity.setExpirationDateMonth(DBUtility.getSafeStringOfNull(
                cardExpiry1, PaymentValidators.Credit.CARDEXPIRY1));
            // 有効期限（年）
            entity.setExpirationDateYear(DBUtility.getSafeStringOfNull(
                cardExpiry2, PaymentValidators.Credit.CARDEXPIRY2));
            // 非対面取引結果状態
            entity.setWebDealResultStatusUid(DealResultStatus.SUCCESS.getUid());
            // 支払区分
            entity.setCreditPaymentTypeUid(getSafePaymode(payMode));
             // 非対面取引状態
            entity.setWebDealStatusUid(getWebDealStatus(paymentRequest));
            // 操作種別
            entity.setOperateTypeUid(getOperationType(paymentRequest));
            // 更新日時
            entity.setModifiedDate(now);
            // 更新ユーザUID
            entity.setModifyUserEntity(getClientCompanyUser());
            webDealDao.update(entity);

            // 非対面取引履歴
            now = DateUtility.getCurrentDate();
            WebDealHistoryEntity webDealHistoryEntity = new WebDealHistoryEntity();
            // 取引金額
            webDealHistoryEntity.setDealAmount(entity.getDealAmount());
            // 変更後取引金額
            webDealHistoryEntity.setModifiedDealAmount(entity.getDealAmount());
            // カード番号（マスク）
            webDealHistoryEntity.setCardNoMask(entity.getCardNoMask());
            // カード番号（下4桁）
            webDealHistoryEntity.setCardNoLast4digits(entity.getCardNoLast4digits());
            // 有効期限（月）
            webDealHistoryEntity.setExpirationDateMonth(entity.getExpirationDateMonth());
            // 有効期限（年）
            webDealHistoryEntity.setExpirationDateYear(entity.getExpirationDateYear());
            // 売上日
            if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
                == getDealOperationType(paymentRequest)) {
                webDealHistoryEntity.setCaptureDay(now);
            }
            // 売上予約日
            if (DealOperationType.RECEIPT_AUTH.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.RECEIPT_AUTH_CAPTURE_RESERVE.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH.getUid()
                == getDealOperationType(paymentRequest)
                || DealOperationType.AUTH_CAPTURE_RESERVE.getUid()
                == getDealOperationType(paymentRequest)) {
                webDealHistoryEntity.setCaptureReserveDay(captureReserveDay);
            }
            // 端末処理通番
            webDealHistoryEntity.setTerminalSerialNo(CapsRequestAuthory.getTerminalSerialNo(
                capsRequestAuthory.getLocalUsedResrvArea()));
            // 結果コード
            webDealHistoryEntity.setResultCd(PaymentErrorCode.Credit.OL_SUCCESS);
            // 取引更新日時
            webDealHistoryEntity.setDealModifiedDate(now);
            // 処理時間(msec)
            webDealHistoryEntity.setProcessTime(getProcessTime());
            // 結果種別
            webDealHistoryEntity.setResultType(true);
            // 非対面取引UID
            webDealHistoryEntity.setWebDealEntity(entity);
            // 取引種別
            webDealHistoryEntity.setDealTypeUid(getDealType(paymentRequest));
            // 非対面取引結果状態
            webDealHistoryEntity.setWebDealResultStatusUid(DealResultStatus.SUCCESS.getUid());
            // 取引操作種別
            webDealHistoryEntity.setDealOperationTypeUid(getDealOperationType(paymentRequest));
            // 操作種別
            webDealHistoryEntity.setOperateTypeUid(getOperationType(paymentRequest));
            // 非対面取引状態
            webDealHistoryEntity.setWebDealStatusUid(getWebDealStatus(paymentRequest));
            // 登録日時
            webDealHistoryEntity.setRegisteredDate(now);
            // 登録ユーザUID
            webDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
            // ECI
            webDealHistoryEntity.setEci(eciType);
            // 3-D認証有の場合のみ以下の項目も登録
            if (mpiResponseBase != null) {
                // 3Dセキュア認証結果－VERes
                webDealHistoryEntity.setVeres(mpiResponseBase.getAuthAvailable());
                // 3Dセキュア認証結果－PARes
                webDealHistoryEntity.setPares(mpiResponseBase.getAuthResult());
            }
            webDealHistoryDao.insert(webDealHistoryEntity);
            this.webDealHistoryEntity = webDealHistoryEntity;

            // 保持カード情報の更新
            insertOrUpdateHoldingCard(entity, keepCardEntity);

            // センター取引の登録
            insertCenterAndCenterHistory(entity,
                webDealHistoryEntity,
                capsRequestAuthory,
                capsResponseAuthory,
                paymentRequest,
                mpiResponseBase);

            commitTenantTransaction();
        } finally {
            rollbackTenantTransaction();
        }
    }


    /**
     * <p>
     * センター取引とセンター取引履歴の挿入。
     * </p>
     *
     * @param entity 非対面取引エンティティ
     * @param webDealHistoryEntity 非対面取引履歴エンティティ
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentRequest 決済共通リクエスト
     * @param mpiResponseBase MPIレスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected void insertCenterAndCenterHistory(WebDealEntity entity,
        WebDealHistoryEntity webDealHistoryEntity,
        CapsRequestAuthory capsRequestAuthory,
        CapsResponseAuthory capsResponseAuthory,
        PaymentRequest paymentRequest,
        MpiResponseBase mpiResponseBase) throws PaymentException {

        CenterDealDao centerDealDao = new CenterDealDao(getTenantSession());
        CenterDealHistoryDao centerDealHistoryDao = new CenterDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();

        SecureAuthResultEntity secureAuthResultEntity = null;
        if (mpiResponseBase != null) {
            // 3-Dセキュアのインサート、センター取引にＵＩＤも必要なため左記に実行
            SecureAuthResultDao secureAuthResultDao = new SecureAuthResultDao(getTenantSession());
            secureAuthResultEntity = new SecureAuthResultEntity();
            secureAuthResultEntity.setMessageVersion(mpiResponseBase.getMsgVersionNo());
            secureAuthResultEntity.setTransactionId(mpiResponseBase.getTransactionId());
            secureAuthResultEntity.setTransactionStatus(mpiResponseBase.getAuthResult());
            secureAuthResultEntity.setCavvAlgorithm(mpiResponseBase.getCavva());
            secureAuthResultEntity.setCavv(mpiResponseBase.getCavv());
            secureAuthResultEntity.setEci(mpiResponseBase.getEci());
            secureAuthResultEntity.setRegisteredDate(now);
            secureAuthResultEntity.setRegisterUserEntity(getClientCompanyUser());
            secureAuthResultDao.insert(secureAuthResultEntity);

        }

        // システム日付を取得
        now = DateUtility.getCurrentDate();
        // センタ取引の更新
        CenterDealEntity centerDealEntity = new CenterDealEntity();

        // 加盟店契約会社コード
        centerDealEntity.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
        // 伝票番号
        centerDealEntity.setPaymentNo(salesSlipNo);
        // 注文番号
        centerDealEntity.setOrderNo(lidM);
        // 加盟店名称
        centerDealEntity.setMemberStoreName(getStoreEntity().getMemberStoreName());
        // 加盟店名称（カナ）
        centerDealEntity.setMemberStoreNameKana(getStoreEntity().getMemberStoreNameKana());
        // 商品コード
        centerDealEntity.setItemCd(capsRequestAuthory.getCmdtCode());
        // 分割回数
        centerDealEntity.setInstallmentCount(Integer.parseInt(installCount));
        // 非対面取引UID
        centerDealEntity.setWebDealEntity(entity);

        //受付与信即時売上の場合、売上の取引種別/状態をセットする。
        if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)
            || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)) {
            // センター取引種別（売上）
            centerDealEntity.setCenterDealTypeUid(CenterDealType.CAPTURE.getUid());
            // センター取引状態（売上）
            centerDealEntity.setCenterDealStatusUid(CenterDealStatus.CAPTURE.getUid());
        } else {
            // センター取引種別(与信）
            centerDealEntity.setCenterDealTypeUid(CenterDealType.AUTH.getUid());
            // センター取引状態(与信）
            centerDealEntity.setCenterDealStatusUid(CenterDealStatus.AUTH.getUid());
        }

        // 非対面取引結果状態
        centerDealEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
        // 支払区分
        centerDealEntity.setCreditPaymentTypeUid(getSafePaymode(payMode));
        // カード会社
        centerDealEntity.setCreditCardCoEntity(creditCardCoEntity);
        // 3Dセキュア認証結果 エンティティ
        centerDealEntity.setSecureAuthResultEntity(secureAuthResultEntity);
        // 登録日時
        centerDealEntity.setRegisteredDate(now);
        // 登録ユーザ
        centerDealEntity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        centerDealEntity.setModifiedDate(now);
        // 更新ユーザ
        centerDealEntity.setModifyUserEntity(getClientCompanyUser());

        centerDealDao.insert(centerDealEntity);

        // 取引履歴（受付）の挿入
        now = DateUtility.getCurrentDate();

        // 管理サイト呼び出しの際は受付レコードは登録しない
        if (PaymentConst.Common.USER_EXTERNAL.equals(getClientCompanyUser().getUserId())) {

            CenterDealHistoryEntity centerDealHistoryEntity = new CenterDealHistoryEntity();
            // 加盟店契約会社コード
            centerDealHistoryEntity.setMemberStoreCoCd(recvCoCode);
            // 取引金額（要求）
            centerDealHistoryEntity.setDealAmountRequest(DBUtility.getSafeInteger(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT), PaymentValidators.Credit.AMOUNT));
            // 商品コード
            centerDealHistoryEntity.setItemCd(DBUtility.getSafeStringOfNull(goods, PaymentValidators.Credit.GOODS));
            // 加盟店業種コード
            centerDealHistoryEntity.setMemberStoreCategoryCd(getStoreEntity().getMemberStoreCategoryCd());
            // 加盟店会社コード
            centerDealHistoryEntity.setMemberStoreCompanyCd(getStoreEntity().getMemberStoreCompanyCd());
            // 加盟店端末番号
            centerDealHistoryEntity.setMemberStoreTerminalNo(getCreditTerminalEntity().getCompanyTerminalId());
            // 加盟店番号
            centerDealHistoryEntity.setMemberStoreNo(memberStoreNo);
            // 取引結果種別
            centerDealHistoryEntity.setDealResultType(true);
            // 処理時間(msec)
            centerDealHistoryEntity.setProcessTime(0L);
            // 非対面取引履歴
            centerDealHistoryEntity.setWebDealHistoryEntity(webDealHistoryEntity);
            // センター取引
            centerDealHistoryEntity.setCenterDealEntity(centerDealEntity);
            // センター取引種別
            centerDealHistoryEntity.setCenterDealTypeUid(CenterDealType.RECEIPT.getUid());
            // 非対面取引結果状態
            centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
            // センター取引状態
            centerDealHistoryEntity.setCenterDealStatusUid(CenterDealStatus.RECEIPT.getUid());
            // 非対面取引結果状態
            centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
            // 売上ファイル状態
            centerDealHistoryEntity.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
            // 売上ファイル送信状態
            centerDealHistoryEntity.setCapFileExportStatusUid(CapFileExportStatus.EXCLUDED.getUid());
            // 支払区分
            centerDealHistoryEntity.setCreditPaymentTypeUid(getSafePaymode(payMode));
            // 登録日時
            centerDealHistoryEntity.setRegisteredDate(now);
            // 登録ユーザ
            centerDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
            // 更新日時
            centerDealHistoryEntity.setModifiedDate(now);
            // 更新ユーザ
            centerDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());

            centerDealHistoryDao.insert(centerDealHistoryEntity);

        }

        // 取引履歴（与信）の挿入
        now = DateUtility.getCurrentDate();
        CenterDealHistoryEntity centerDealHistoryEntityAuth = new CenterDealHistoryEntity();
        // 加盟店契約会社コード
        centerDealHistoryEntityAuth.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
        // プロセシングコード
        centerDealHistoryEntityAuth.setProcessingCd(capsRequestAuthory.getProcessingCode());
        // 取引金額（要求）
        centerDealHistoryEntityAuth.setDealAmountRequest(StringFormatter.toInteger(capsRequestAuthory.getAmount()));
        // 現地取引日時
        centerDealHistoryEntityAuth.setLocalDealDate(
            DateUtility.convertYYMMDDHHMMSSToDate(capsRequestAuthory.getLocalTrdDate()));
        // 商品コード
        centerDealHistoryEntityAuth.setItemCd(capsRequestAuthory.getCmdtCode());
        // POSデータコード
        centerDealHistoryEntityAuth.setPosDataCd(capsRequestAuthory.getPosDataCode());
        // 加盟店業種コード
        centerDealHistoryEntityAuth.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
        // 加盟店会社コード
        centerDealHistoryEntityAuth.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
        // 加盟店端末番号
        centerDealHistoryEntityAuth.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
        // 加盟店番号
        centerDealHistoryEntityAuth.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
        // 国内使用予約域－端末識別番号
        centerDealHistoryEntityAuth.setTerminalIdNo(
            CapsRequestAuthory.getTerminalIdNo(capsRequestAuthory.getLocalUsedResrvArea()));
        // 国内使用予約域－端末処理通番
        centerDealHistoryEntityAuth.setTerminalSerialNo(
            CapsRequestAuthory.getTerminalSerialNo(capsRequestAuthory.getLocalUsedResrvArea()));

        if (mpiResponseBase != null) {
            // カードネット拡張使用域－MVN（A03）
            centerDealHistoryEntityAuth.setCardnetMvnA03(
                CapsRequestAuthory.getCardnetMvnA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            // カードネット拡張使用域－TI（A03）
            centerDealHistoryEntityAuth.setCardnetTiA03(
                CapsRequestAuthory.getCardnetTiA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            // カードネット拡張使用域－TS（A03）
            centerDealHistoryEntityAuth.setCardnetTsA03(
                CapsRequestAuthory.getCardnetTsA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            // カードネット拡張使用域－CAVVA（A03）
            centerDealHistoryEntityAuth.setCardnetCavvaA03(
                CapsRequestAuthory.getCardnetCavvaA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            // カードネット拡張使用域－CAVV（A03）
            centerDealHistoryEntityAuth.setCardnetCavvA03(
                CapsRequestAuthory.getCardnetCavvA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
            // カードネット拡張使用域－ECI（A03）
            centerDealHistoryEntityAuth.setCardnetEciA03(
                CapsRequestAuthory.getCardnetEciA03ForTds(capsRequestAuthory.getJcnExpResrvArea()));
        }

        // レスポンスコード
        centerDealHistoryEntityAuth.setResponseCd(capsResponseAuthory.getResponseCode());
        // アクションコード
        centerDealHistoryEntityAuth.setActionCd(StringFormatter.toInteger(capsResponseAuthory.getActionCode()));
        // 取引金額（応答）
        centerDealHistoryEntityAuth.setDealAmountResponse(StringFormatter.toInteger(capsResponseAuthory.getAmount()));
        // システムトレースオーディットナンバ
        centerDealHistoryEntityAuth.setSystemTraceAuditNumber(capsResponseAuthory.getSta());
        // 精査日
        centerDealHistoryEntityAuth.setCheckDay(DateUtility.convertYYMMDDToDate(capsResponseAuthory.getScrtDate()));
        // リトリーバルリファレンスナンバ
        centerDealHistoryEntityAuth.setRetrievalRefNumber(capsResponseAuthory.getRtRefNo());
        // 承認コード
        centerDealHistoryEntityAuth.setAuthorizationCd(capsResponseAuthory.getApproveCode());
        // 個社使用予約域
        centerDealHistoryEntityAuth.setCompanyUseReserveArea(capsResponseAuthory.getComUsedResrvArea());
        // 注文番号
        centerDealHistoryEntityAuth.setOrderNo(lidM);
        // 売上日
        if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)
            || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)) {
            centerDealHistoryEntityAuth.setCaptureDay(now);
        }
        // 取引結果種別
        centerDealHistoryEntityAuth.setDealResultType(true);
        // 処理時間(msec)
        centerDealHistoryEntityAuth.setProcessTime(centerProcEnd - centerProcStart);
        // 非対面取引履歴
        centerDealHistoryEntityAuth.setWebDealHistoryEntity(webDealHistoryEntity);
        // センター取引
        centerDealHistoryEntityAuth.setCenterDealEntity(centerDealEntity);
        // センター取引種別
        centerDealHistoryEntityAuth.setCenterDealTypeUid(CenterDealType.AUTH.getUid());
        // 非対面取引結果状態
        centerDealHistoryEntityAuth.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
        // センター取引状態
        centerDealHistoryEntityAuth.setCenterDealStatusUid(CenterDealStatus.AUTH.getUid());
        // 売上ファイル状態
        centerDealHistoryEntityAuth.setCapFileStatusUid(CapFileStatus.EXCLUDED.getUid());
        // 売上ファイル送信状態
        centerDealHistoryEntityAuth.setCapFileExportStatusUid(
                CapFileExportStatus.EXCLUDED.getUid());
        // 支払区分
        centerDealHistoryEntityAuth.setCreditPaymentTypeUid(getSafePaymode(payMode));
        // 登録日時
        centerDealHistoryEntityAuth.setRegisteredDate(now);
        // 登録ユーザUID
        centerDealHistoryEntityAuth.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        centerDealHistoryEntityAuth.setModifiedDate(now);
        // 更新ユーザUID
        centerDealHistoryEntityAuth.setModifyUserEntity(getClientCompanyUser());

        centerDealHistoryDao.insert(centerDealHistoryEntityAuth);

        // 与信即時売上の場合、売上のセンター取引履歴を登録する。
        if (DealOperationType.RECEIPT_AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)
            || DealOperationType.AUTH_IMMEDIATE_CAPTURE.getUid()
            == getDealOperationType(paymentRequest)) {
            insertCenterCuptureHistory(entity,
                webDealHistoryEntity,
                centerDealEntity,
                capsRequestAuthory,
                capsResponseAuthory,
                paymentRequest);
        }

    }


    /**
     * <p>
     * センター取引履歴（売上）の生成。
     * </p>
     *
     * @param entity 非対面取引エンティティ
     * @param webDealHistoryEntity 非対面取引履歴エンティティ
     * @param centerDealEntity センター取引
     * @param capsRequestAuthory 接続モジュールリクエスト
     * @param capsResponseAuthory 接続モジュールレスポンス
     * @param paymentRequest 決済共通リクエスト
     */
    protected void insertCenterCuptureHistory(WebDealEntity entity,
        WebDealHistoryEntity webDealHistoryEntity,
        CenterDealEntity centerDealEntity,
        CapsRequestAuthory capsRequestAuthory,
        CapsResponseAuthory capsResponseAuthory,
        PaymentRequest paymentRequest)  {

        CenterDealHistoryDao centerDealHistoryDao = new CenterDealHistoryDao(getTenantSession());

        // システム日付を取得
        Date now = DateUtility.getCurrentDate();
        CenterDealHistoryEntity centerDealHistoryEntity = new CenterDealHistoryEntity();
        // 加盟店契約会社コード
        centerDealHistoryEntity.setMemberStoreCoCd(capsRequestAuthory.getIndcCompCode());
        // 取引金額（要求）
        centerDealHistoryEntity.setDealAmountRequest(StringFormatter.toInteger(capsRequestAuthory.getAmount()));
        // 商品コード
        centerDealHistoryEntity.setItemCd(capsRequestAuthory.getCmdtCode());
        // POSデータコード
        centerDealHistoryEntity.setPosDataCd(capsRequestAuthory.getPosDataCode());
        // 加盟店業種コード
        centerDealHistoryEntity.setMemberStoreCategoryCd(capsRequestAuthory.getMbrStoreTypeCode());
        // 加盟店会社コード
        centerDealHistoryEntity.setMemberStoreCompanyCd(capsRequestAuthory.getMbrStoreCompCode());
        // 加盟店端末番号
        centerDealHistoryEntity.setMemberStoreTerminalNo(capsRequestAuthory.getMbrStoreTermNo());
        // 加盟店番号
        centerDealHistoryEntity.setMemberStoreNo(capsRequestAuthory.getMbrStoreNo());
        // 国内使用予約域－端末識別番号
        centerDealHistoryEntity.setTerminalIdNo(
            CapsRequestAuthory.getTerminalIdNo(capsRequestAuthory.getLocalUsedResrvArea()));
        // 国内使用予約域－端末処理通番
        centerDealHistoryEntity.setTerminalSerialNo(
            CapsRequestAuthory.getTerminalSerialNo(capsRequestAuthory.getLocalUsedResrvArea()));
        // 取引金額（応答）
        centerDealHistoryEntity.setDealAmountResponse(StringFormatter.toInteger(capsResponseAuthory.getAmount()));
        // 承認コード
        centerDealHistoryEntity.setAuthorizationCd(capsResponseAuthory.getApproveCode());
        // 注文番号
        centerDealHistoryEntity.setOrderNo(lidM);
        // 売上日
        centerDealHistoryEntity.setCaptureDay(now);
        // 取引結果種別
        centerDealHistoryEntity.setDealResultType(true);
        // 処理時間(msec)
        centerDealHistoryEntity.setProcessTime(0L);
        // 非対面取引履歴
        centerDealHistoryEntity.setWebDealHistoryEntity(webDealHistoryEntity);
        // センター取引
        centerDealHistoryEntity.setCenterDealEntity(centerDealEntity);
        // センター取引種別
        centerDealHistoryEntity.setCenterDealTypeUid(CenterDealType.CAPTURE.getUid());
        // 非対面取引結果状態
        centerDealHistoryEntity.setWebDealResultStatusUid(WebDealResultStatus.SUCCESS.getUid());
        // センター取引状態
        centerDealHistoryEntity.setCenterDealStatusUid(CenterDealStatus.CAPTURE.getUid());
        // 売上ファイル状態
        centerDealHistoryEntity.setCapFileStatusUid(CapFileStatus.OPERATING_BEFORE.getUid());
        // 売上ファイル送信状態
        centerDealHistoryEntity.setCapFileExportStatusUid(
                CapFileExportStatus.OPERATING_BEFORE.getUid());
        // 支払区分
        centerDealHistoryEntity.setCreditPaymentTypeUid(getSafePaymode(payMode));
        // 登録日時
        centerDealHistoryEntity.setRegisteredDate(now);
        // 登録ユーザUID
        centerDealHistoryEntity.setRegisterUserEntity(getClientCompanyUser());
        // 更新日時
        centerDealHistoryEntity.setModifiedDate(now);
        // 更新ユーザUID
        centerDealHistoryEntity.setModifyUserEntity(getClientCompanyUser());

        centerDealHistoryDao.insert(centerDealHistoryEntity);

    }


    /**
     * <p>取引情報のロックと状態チェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param retryFlg リトライフラグ
     * @return ロック済非対面取引エンティティ
     * @throws PaymentException 状態チェックエラー
     */
    protected WebDealEntity lockWebDeal(
        PaymentRequest paymentRequest, boolean retryFlg) throws PaymentException {

        WebDealEntity newWebDealEntity = null;
        try {
            // トランザクションの開始
            beginTenantTransaction();
            // 非対面取引の取得
            WebDealDao webDealDao = new WebDealDao(getTenantSession());
            List<WebDealEntity> webDealEntityList =
                webDealDao.findWebDealByOrderId(paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID));
            WebDealEntity webDealEntityLock = null;
            if (!webDealEntityList.isEmpty()) {
                webDealEntityLock = webDealEntityList.get(0);
                webDealEntityLock = webDealDao.getAndLock(WebDealEntity.class, webDealEntityLock.getWebDealUid());

                // 取引情報の状態チェック
                if (webDealEntityLock.isLockFlg()) {
                    throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01003);
                }

                // 受付許容時間をプロパティから取得
                ApplicationProperty appProperty = ApplicationConfig.getApplicationProperty();
                int hour = appProperty.getIntValue(ApplicationProperty.PSSGW_CORE_CREDIT_DIRECT_AUTH_ALLOWED_TIME);
                Date allowedTime = webDealEntityLock.getLastModifiedDate();
                Date compDate = DateUtility.addDateTime(allowedTime, hour, 0, 0);

                // {非対面取引.非対面取引状態}=(受付) 、且つ({非対面取引.最終更新日}+受付許容時間)<現在日時の場合
                // 認証バイパス機能がON場合、本処理は実行しない
                String authBypassFlg = paymentRequest.getValue(PaymentRequest.Keys.Secret.CREDIT_AUTH_BYPASS);

                if (!PaymentConst.Common.FLG_ON.equals(authBypassFlg)) {
                    if (WebDealStatus.RECEIPT.getUid() == webDealEntityLock.getWebDealStatusUid().intValue()
                        && (compDate.compareTo(DateUtility.getCurrentDate()) < 0)) {
                        throw new PaymentException(PaymentErrorCode.Credit.ERR_WEB_AUTH_DEAL_STATUS_ERR);
                    }
                }

                // 処理中に更新
                Date now = DateUtility.getCurrentDate();
                // ロックフラグ
                webDealEntityLock.setLockFlg(true);
                // 操作種別
                webDealEntityLock.setOperateTypeUid(getOperationType(paymentRequest));
                // 取引種別
                webDealEntityLock.setDealTypeUid(getDealType(paymentRequest));
                // 取引操作種別
                webDealEntityLock.setDealOperationTypeUid(getDealOperationType(paymentRequest));
                // 非対面取引結果状態
                webDealEntityLock.setWebDealResultStatusUid(WebDealResultStatus.OPERATING.getUid());
                // 最終取引更新日時
                webDealEntityLock.setLastDealModifiedDate(now);
                // 最終更新日時
                webDealEntityLock.setLastModifiedDate(now);
                // 最終結果コード
                webDealEntityLock.setLastResultCd(PaymentErrorCode.Credit.OL_SUCCESS);
                // 更新日時
                webDealEntityLock.setModifiedDate(now);
                // 更新ユーザUID
                webDealEntityLock.setModifyUserEntity(getClientCompanyUser());

                webDealDao.update(webDealEntityLock);
                newWebDealEntity = webDealEntityLock;

            } else {
                // システム日付を取得
                Date now = DateUtility.getCurrentDate();

                // 新規取引の場合
                WebDealEntity webNewDealEntity = new WebDealEntity();
                // 受注番号
                webNewDealEntity.setOrderNo(DBUtility.getSafeString(
                    paymentRequest.getValue(PaymentRequest.Keys.Credit.ORDERID), PaymentValidators.Credit.ORDERID));
                // 取引金額
                webNewDealEntity.setDealAmount(0);
                // 分割回数
                webNewDealEntity.setInstallmentCount(0);
                // 操作可能フラグ
                webNewDealEntity.setOperationPossibleFlg(true);
                // ロックフラグ
                webNewDealEntity.setLockFlg(true);
                // エラー回数
                webNewDealEntity.setErrorCount(0);
                // 結果種別
                webNewDealEntity.setResultType(true);
                // 受付日
                webNewDealEntity.setReceiptDate(now);
                // インキューフラグ
                webNewDealEntity.setInQueueFlg(false);
                // 非対面取引結果状態
                webNewDealEntity.setWebDealResultStatusUid(WebDealResultStatus.OPERATING.getUid());
                // 取引種別
                webNewDealEntity.setDealTypeUid(getDealType(paymentRequest));
                // 支払区分
                webNewDealEntity.setCreditPaymentTypeUid(CreditPaymentType.LUMP.getUid());
                // 非対面取引状態
                webNewDealEntity.setWebDealStatusUid(WebDealStatus.RECEIPT.getUid());
                // 端末UID
                webNewDealEntity.setTerminalEntity(getTerminalEntity());
                // カード状態
                webNewDealEntity.setCardStatusUid(CardStatus.AVAILABLE.getUid());
                // 取引操作種別
                webNewDealEntity.setDealOperationTypeUid(getDealOperationType(paymentRequest));
                // 決済手段
                webNewDealEntity.setPaymentWayUid(PaymentWay.CREDIT.getUid());
                // 店舗UID
                webNewDealEntity.setStoreEntity(getStoreEntity());
                // 決済種別
                webNewDealEntity.setPaymentTypeUid(PaymentType.CREDIT.getUid());
                // 操作種別
                webNewDealEntity.setOperateTypeUid(getOperationType(paymentRequest));
                // 登録日時
                webNewDealEntity.setRegisteredDate(now);
                // 登録ユーザUID
                webNewDealEntity.setRegisterUserEntity(getClientCompanyUser());
                // 更新日時
                webNewDealEntity.setModifiedDate(now);
                // 更新ユーザUID
                webNewDealEntity.setModifyUserEntity(getClientCompanyUser());

                try {
                    webDealDao.insert(webNewDealEntity);
                } catch (ConstraintViolationException ce) {
                    if (PaymentConst.Common.ERR_CD_DUPLICATE_KEY_VALUE.equals(ce.getSQLState())) {
                        // 一意制約エラーの場合、リトライ
                        if (retryFlg) {
                            return null;
                        } else {
                            throw ce;
                        }
                    } else {
                        throw ce;
                    }
                }

                newWebDealEntity = webNewDealEntity;
            }

            commitTenantTransaction();

            return newWebDealEntity;
        } finally {
            rollbackTenantTransaction();
        }

    }

    /**
     * <p>売上予約日のチェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param webDealEntity 非対面取引
     * @throws PaymentException 決済サービス例外
     */
    protected void validateReservedSalesDate(PaymentRequest paymentRequest,
        WebDealEntity webDealEntity) throws PaymentException {
        // 決済共通リクエストから売上予約日を取得
        String reservedSalesDate = paymentRequest.getValue(PaymentRequest.Keys.Credit.RESERVEDSALESDATE);
        if (PaymentValidators.NOT_EMPTY.validate(reservedSalesDate)) {
            // <決済共通リクエスト.売上予約日>の属性・桁数チェック
            if (!PaymentValidators.Credit.RESERVEDSALESDATE.validate(reservedSalesDate)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_WEB_AUTH_REQUEST_RESERVED_SALES_DATE);
            }
        }

        // 売上予定日チェック
        checkReservedSalesDate(paymentRequest, webDealEntity);
    }

    /**
     * <p>受付処理。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param keepCardEntity お預かりカード情報
     * @throws PaymentException 決済サービス例外
     */
    protected void authEntry(PaymentRequest paymentRequest, KeepCardEntity keepCardEntity) throws PaymentException {

        // 次操作完了からDB登録内容が変更になるためフラグ制御
        receiptStartFlg = true;

        // 決済共通リクエスト情報の入力チェック
        validateAuthParam(paymentRequest, keepCardEntity);

        // センター取引開始(受付処理の入力チェックが終わった後はセンター取引ありとみなしDBに記録する)
        centerDealFlg = true;

    }

    /**
     * <p>分割回数取得。</p>
     * OrderLine踏襲で、一括、ボーナス一括、リボ払いの場合は1を返す
     *
     * @param paymentRequest 決済共通リクエスト
     * @param payMode 支払区分
     * @return 支払区分
     */
    protected String getInstallCountInfo(PaymentRequest paymentRequest,
        String payMode) {

        String installCount = null;

        if (Integer.toString(CreditPaymentType.BONUS_COMB.getUid()).equals(payMode)
            || Integer.toString(CreditPaymentType.INSTALLMENT.getUid()).equals(payMode)) {
            // 支払区分がボーナス併用(31)または分割(61)の場合はリクエストの値を返却

            if (PaymentValidators.NOT_EMPTY.validate(this.installCount)) {
                return this.installCount;
            }

            installCount = paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLCOUNT);
        } else {
            // 支払区分が一括(10)、ボーナス一括(21)、リボ払い(80)の場合はリクエストの値を返却
            installCount = LUMP_INSTALL_COUNT;
        }
        return installCount;

    }

    /**
     * <p>与信受付時入力チェック。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param keepCardEntity お預かりカード情報
     * @throws PaymentException 決済サービス例外
     */
    protected void validateAuthParam(PaymentRequest paymentRequest,
        KeepCardEntity keepCardEntity) throws PaymentException {

        // 決済共通リクエストのメンバ変数への設定
        if (!authResultFlg) {
            this.goods = paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS);
            if (keepCardEntity == null) {
                pan = getEditCardNo();
                cardExpiry1 = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1);
                cardExpiry2 = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2);
            } else {
                pan = decryptPan(keepCardEntity.getCardNoEncryption());
                cardExpiry1 = keepCardEntity.getExpirationDateMonth();
                cardExpiry2 = keepCardEntity.getExpirationDateYear();
            }
            payMode = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMODE);
            if (!(Integer.toString(CreditPaymentType.BONUS_COMB.getUid())
                .equals(payMode) || Integer.toString(CreditPaymentType.INSTALLMENT.getUid())
                .equals(payMode))) {
                installCount = LUMP_INSTALL_COUNT;
            } else {
                installCount = paymentRequest.getValue(PaymentRequest.Keys.Credit.INSTALLCOUNT);
            }

            recvCoCode = paymentRequest.getValue(PaymentRequest.Keys.Credit.RECVCOCODE);
            // 保持カード更新
            addCardFlg = true;
        }

        // 売上予約日の入力チェック
        validateReservedSalesDate(paymentRequest, webDealEntity);

        // <決済共通リクエスト.商品コード>の入力ﾁｪｯク
        if (!authResultFlg) {
            if (PaymentValidators.NOT_EMPTY.validate(goods)) {
                if (!PaymentValidators.Credit.GOODS.validate(goods)) {
                    throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01112);
                }
            } else {
                this.goods = getCreditTerminalEntity().getDefaultItemCd();
            }
        }

        // <決済共通リクエスト.オプション1>の入力ﾁｪｯク
        String option1 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1);
        if (PaymentValidators.NOT_EMPTY.validate(option1)) {
            if (!PaymentValidators.Credit.OPTION1.validate(option1)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01108);
            }
        }

        // <決済共通リクエスト.オプション2>の入力ﾁｪｯク
        String option2 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2);
        if (PaymentValidators.NOT_EMPTY.validate(option2)) {
            if (!PaymentValidators.Credit.OPTION2.validate(option2)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01109);
            }
        }

        // <決済共通リクエスト.オプション3>の入力ﾁｪｯク
        String option3 = paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3);
        if (PaymentValidators.NOT_EMPTY.validate(option3)) {
            if (!PaymentValidators.Credit.OPTION3.validate(option3)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01110);
            }
        }

        // カード番号
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(pan)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04802);
        }
        if (!PaymentValidators.Credit.PAN.validate(pan)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01102);
        }

        // 有効期限（月）
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(cardExpiry1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04804);
        }

        if (!PaymentValidators.Credit.CARDEXPIRY1.validate(cardExpiry1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01104);
        }

        // 有効期限（年）
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(cardExpiry2)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04803);
        }

        if (!PaymentValidators.Credit.CARDEXPIRY2.validate(cardExpiry2)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01103);
        }

        // 支払区分
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(payMode)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04805);
        }

        if (!PaymentValidators.Credit.PAYMODE.validate(payMode)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE00801);
        }

        // 分割回数
        installCount = getInstallCountInfo(paymentRequest, payMode);
        // 支払区分がボーナス併用(31)または分割(61)の場合にチェック実施
        if (Integer.toString(CreditPaymentType.BONUS_COMB.getUid())
            .equals(payMode) || Integer.toString(CreditPaymentType.INSTALLMENT.getUid())
            .equals(payMode)) {
            // 必須チェック
            if (!PaymentValidators.NOT_EMPTY.validate(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
            if (!PaymentValidators.Credit.INSTALLCOUNT.validate(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
            // 分割回数に0回及び1回を指定が指定された場合、エラー
            if ("0".equals(this.installCount) || LUMP_INSTALL_COUNT.equals(installCount)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01107);
            }
        }

        // 加盟店契約会社コード
        if (!PaymentValidators.NOT_EMPTY.validate(recvCoCode)) {
            creditCardCoEntity = PaymentLogicCreditCommons.dispachCardCompany(this.pan,
                getCreditTerminalEntity().getTerminalEntity().getTerminalId(),
                false,
                false,
                getCommonSession());
            recvCoCode = creditCardCoEntity.getMemberStoreCoCd();
        }

        // カード会社の存在チェック
        checkCreditCardCompany(paymentRequest);
        if (creditCardCoEntity == null) {
            CreditCardCompanyDao creditCardCompanyDao = new CreditCardCompanyDao(getCommonSession());
            this.creditCardCoEntity = creditCardCompanyDao.findCreditCardCompany(recvCoCode);
            if (creditCardCoEntity == null) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04807);
            }
        }

        // 提携先判定
        Map<String, Object> allianceMap = PaymentLogicCreditCommons.allianceDecision(
            recvCoCode, pan, payMode, getCreditTerminalEntity().getTerminalEntity().getTerminalId(),
            false, getCommonSession());
        if (allianceMap.get(PaymentLogicCreditCommons.AFFILIATED_CARD_KEY) != null) {
            this.affiliatedCardEntity =
                (AffiliatedCardEntity) allianceMap.get(PaymentLogicCreditCommons.AFFILIATED_CARD_KEY);
        }
        this.memberStoreNo = (String) allianceMap.get(PaymentLogicCreditCommons.MEMBER_STORE_CARD_KEY);

        // 取引金額
        String amount = paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT);
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(amount)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04806);
        }

        if (!PaymentValidators.Credit.AMOUNT.validate(amount)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01111);
        }

    }

    /**
     * <p>CAPSオーソリリクエスト生成。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return CAPSオーソリリクエスト
     * @throws PaymentException 決済サービス例外
     */
    protected abstract CapsRequestAuthory createCapsRequestAuthory(PaymentRequest paymentRequest)
        throws PaymentException;

    /**
     * <p>与信取引に必要な情報を設定する。</p>
     * <p>3-D認証結果確認用。</p>
     *
     * @param goods 商品コード
     * @param pan カード番号
     * @param cardExpiry1 有効期限(月)
     * @param cardExpiry2 有効期限(年)
     * @param payMode 支払区分
     * @param installCount 分割回数
     * @param recvCoCode 加盟店契約会社コード
     * @throws PaymentException 決済サービス例外
     */
    protected void setAuthDealInfo(String goods, String pan, String cardExpiry1, String cardExpiry2, String payMode,
        String installCount, String recvCoCode) throws PaymentException {

        // カード番号
        this.pan = pan;

        // 有効期限(月)
        this.cardExpiry1 = cardExpiry1;

        // 有効期限(年)
        this.cardExpiry2 = cardExpiry2;

        // 支払区分
        this.payMode = payMode;

        // 分割回数
        this.installCount = installCount;

        // 商品コード
        this.goods = goods;

        // 加盟店契約会社コード
        this.recvCoCode = recvCoCode;

        // 3-D認証結果確認フラグ
        this.authResultFlg = true;

    }

    /**<p>
     * カード情報の入力チェック。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException カード情報エラー
     */
    protected void checkCreditCardCompany(PaymentRequest paymentRequest) throws PaymentException {

        // 加盟店契約会社コード
        String recvCoCode = paymentRequest.getValue(PaymentRequest.Keys.Credit.RECVCOCODE);

        // <決済共通リクエスト.加盟店契約会社コード>の桁数チェック
        if (PaymentValidators.NOT_EMPTY.validate(recvCoCode)) {
            if (!PaymentValidators.Credit.RECVCOCODE
                .validate(recvCoCode)) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_SYE02001);
            }

            // カード会社の存在チェック
            CreditCardCompanyDao creditCardCompanyDao = new CreditCardCompanyDao(getCommonSession());
            creditCardCoEntity = creditCardCompanyDao.findCreditCardCompany(recvCoCode);

            if (creditCardCoEntity == null) {
                throw new PaymentException(PaymentErrorCode.Credit.OL_DLE04807);
            }

        }

    }

    /**<p>保持カードを保存する。</p>
     *
     * @param webDealEntity 非対面取引
     * @param keepCardEntity お預かりカード
     */
    private void insertOrUpdateHoldingCard(WebDealEntity webDealEntity, KeepCardEntity keepCardEntity) {
        // 保持カード
        HoldingCardDao holdingCardDao = new HoldingCardDao(getTenantSession());
        HoldingCardEntity holdingCardEntity = null;
        Date now = DateUtility.getCurrentDate();
        if (webDealEntity.getHoldingCardEntity() != null) {
            holdingCardEntity = holdingCardDao.getAndLock(
                HoldingCardEntity.class, webDealEntity.getHoldingCardEntity().getHoldingCardUid());
            String cardNoEncryption = encryptPan(getSafePan(pan));
            holdingCardEntity.setCardNoEncryption(cardNoEncryption);
            holdingCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(getSafePan(pan)));
            holdingCardEntity.setExpirationDateYear(webDealEntity.getExpirationDateYear());
            holdingCardEntity.setExpirationDateMonth(webDealEntity.getExpirationDateMonth());

            if (keepCardEntity != null) {
                // お預かりカードUID
                holdingCardEntity.setKeepCardEntity(keepCardEntity);
            }

            holdingCardDao.update(holdingCardEntity);
        } else {
            holdingCardEntity = new HoldingCardEntity();
            String cardNoEncryption = encryptPan(getSafePan(pan));
            holdingCardEntity.setCardNoEncryption(cardNoEncryption);
            holdingCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(getSafePan(pan)));
            holdingCardEntity.setExpirationDateYear(DBUtility.getSafeStringOfNull(
                cardExpiry2, PaymentValidators.Credit.CARDEXPIRY2));
            holdingCardEntity.setExpirationDateMonth(DBUtility.getSafeStringOfNull(
                cardExpiry1, PaymentValidators.Credit.CARDEXPIRY1));

            if (keepCardEntity != null) {
                // お預かりカードUID
                holdingCardEntity.setKeepCardEntity(keepCardEntity);
            }
            holdingCardEntity.setRegisteredDate(now);
            holdingCardEntity.setWebDealEntity(webDealEntity);
            holdingCardDao.insert(holdingCardEntity);
        }
    }

    /**<p>
     * お預かりカードテーブルの情報を決済共通レスポンスに設定する。
     * </p>
     *
     * @param keepCardEntity お預かりカードテーブル
     * @param paymentResponse 決済共通レスポンス
     */
    protected void setKeepCardResponse(KeepCardEntity keepCardEntity, PaymentResponse paymentResponse) {
        // カードID
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDID,
            StringUtils.defaultString(keepCardEntity.getCardId()));
        // カードホルダーID
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDHOLDERID,
            StringUtils.defaultString(keepCardEntity.getKeepCardHolderId()));
        // カード番号(一部)
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_MASKEDPAN,
            StringUtils.defaultString(keepCardEntity.getCardNoMask()));
        // 有効期限（月）
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDEXPIRY1,
            StringUtils.defaultString(keepCardEntity.getExpirationDateMonth()));
        // 有効期限（年）
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDEXPIRY2,
            StringUtils.defaultString(keepCardEntity.getExpirationDateYear()));
        // カード状態
        setPaymentResponse(paymentResponse, PaymentResponse.Keys.Credit.WEB_CARDSTATUS,
            StringUtils.defaultString(keepCardEntity.getCardStatusUid().toString()));
    }


    /**
     * <p>共通レスポンス項目設定</p>
     *
     * 再与信時に非対面取引に情報が存在する場合、値を設定する。
     *
     * @param paymentResponse 決済共通レスポンス
     */
    private void setCommonResponse(PaymentResponse paymentResponse) {

        // SALENUM：「非対面取引.最終伝票番号」
        if (PaymentValidators.NOT_EMPTY.validate(webDealEntity.getLastPaymentNo())) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_SALENUM,
                webDealEntity.getLastPaymentNo());

            // AUTHTYPE：「与信タイプ）」 与信の場合のみ設定
            if (this instanceof PaymentLogicCreditDirectAuthCapsImpl) {
                setPaymentResponse(paymentResponse,
                    PaymentResponse.Keys.Credit.WEB_AUTHTYPE,
                    PaymentConst.Credit.AUTH_TYPE_DIRECT_AUTH);
            }
        }

        // LIDM(注文番号)：「非対面取引.最終注文番号」
        if (PaymentValidators.NOT_EMPTY.validate(webDealEntity.getLastOrderNo())) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_LIDM,
                webDealEntity.getLastOrderNo());
        }

        // CANAPPCOD：「非対面取引.最終承認コード」
        if (PaymentValidators.NOT_EMPTY.validate(webDealEntity.getLastAuthorizationNo())) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_CANAPPCOD,
                webDealEntity.getLastAuthorizationNo());
        }

    }

}
