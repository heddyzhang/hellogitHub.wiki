package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit;

import java.util.Date;
import java.util.List;

import jp.co.dnp.pssgw.payment.core.db.dao.common.StoreDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.ClientCompanyEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.WebStoreSettingEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.encrypt.DecryptUtility;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.ClientCompanyStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CreditPaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DepartmentStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.StoreStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.TerminalStatus;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.PaymentLogic;

import org.apache.commons.lang.StringUtils;

/**
 * <p>
 * 非対面クレジットロジッククラス。
 * </p>
 *
 * @author d317450
 */
public abstract class PaymentLogicWebCredit extends PaymentLogic {

    /** EX接続ヴァージョン無し. */
    protected static final String EX_CON_VER_NON = "NON";

    /** EX接続ヴァージョン1.0. */
    protected static final String EX_CON_VER_1_0 = "1.0";

    /** EX接続ヴァージョン1.1. */
    protected static final String EX_CON_VER_1_1 = "1.1";

    /** EX接続ヴァージョン2.0. */
    protected static final String EX_CON_VER_2_0 = "2.0";

    /** 非対面店舗設定エンティティ. */
    private WebStoreSettingEntity webStoreSettingEntity;

    /** 店舗エンティティ. */
    private StoreEntity storeEntity;

    /** 所属エンティティ. */
    private DepartmentEntity departmentEntity;

    /** 契約企業エンティティ. */
    private ClientCompanyEntity clientCompanyEntity;

    /** 端末エンティティ. */
    private TerminalEntity terminalEntity;

    /** クレジット端末エンティティ. */
    private CreditTerminalEntity creditTerminalEntity;

    private DecryptUtility decryptUtility;

    private EncryptUtility encryptUtility;

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author d317450
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicWebCredit(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * 入力パラメータチェック。
     * </p>
     *
     * @author d317450
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 入力パラメータチェックエラー
     */
    protected abstract void validateParam(PaymentRequest paymentRequest) throws PaymentException;

    /**
     * <p>
     * 店舗情報の存在・状態チェック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    protected void findStoreByShopIDAndCheck(PaymentRequest paymentRequest) throws PaymentException {
        List<StoreEntity> listStore = null;

        Date currentDay = DateUtility.getCurrentDay();
        String shopId = paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID);
        if (StringUtils.isNotEmpty(shopId)) {
            // DBから店舗IDをキーに店舗情報を取得する。
            StoreDao dao = new StoreDao(getCommonSession());
            listStore = dao.findStoreByTerminalId(shopId);
        }

        // 検索結果がNULLまたは０件の場合
        if (listStore == null || listStore.size() == 0) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01302);
        }

        storeEntity = listStore.get(0);
        webStoreSettingEntity = storeEntity.getWebStoreSettingEntity();
        departmentEntity = storeEntity.getDepartmentEntity();
        clientCompanyEntity = departmentEntity.getClientCompanyEntity();
        terminalEntity = storeEntity.getTerminalEntitySet().toArray(
            new TerminalEntity[storeEntity.getTerminalEntitySet().size()])[0];
        creditTerminalEntity = terminalEntity.getCreditTerminalEntity();

        // 店舗情報の状態チェック
        // 店舗状態が「使用中」以外の場合
        if (StoreStatus.USED.getUid() != storeEntity.getStoreStatusUid()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
        // 所属状態が「使用中」以外の場合
        if (DepartmentStatus.USED.getUid() != departmentEntity.getDepartmentStatusUid()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
        // 契約企業状態が「使用中」以外の場合
        if (ClientCompanyStatus.USED.getUid() != clientCompanyEntity.getClientCompanyStatusUid()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
        // 端末状態が「使用中」以外の場合
        if (TerminalStatus.USED.getUid() != terminalEntity.getTerminalStatusUid()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }

        // 端末.利用開始日 <= 現在日時 <= 端末.利用終了日でない場合
        if (terminalEntity.getUseStartDay() != null
            && !(terminalEntity.getUseStartDay().compareTo(currentDay) <= 0)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
        if (terminalEntity.getUseEndDay() != null
            && !(0 <= terminalEntity.getUseEndDay().compareTo(currentDay))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }

        // クレジット端末.利用開始日 <= 現在日時 <= クレジット端末.利用終了日でない場合
        if (creditTerminalEntity.getUseStartDay() != null
            && !(creditTerminalEntity.getUseStartDay().compareTo(currentDay) <= 0)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
        if (creditTerminalEntity.getUseEndDay() != null
            && !(0 <= creditTerminalEntity.getUseEndDay().compareTo(currentDay))) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_ACL01306);
        }
    }

    /**
     * <p>
     * Hibernateのテナントスキーマ用Session用契約企業UIDをセットする。
     * </p>
     *
     * @author cc13611
     *
     * @throws PaymentException 契約企業UIDが存在しない場合
     */
    protected void setClientCompanyUid() throws PaymentException {
        if (clientCompanyEntity != null) {
            setClientCompanyUid(clientCompanyEntity.getClientCompanyUid());
        }
    }

    /**
     * <p>
     * EX接続バージョンを取得する。
     * </p>
     *
     * @author cC13611
     *
     * @return EX接続バージョン
     */
    protected String getExConVersion() {
        // EX接続バージョン定義
        String ver = EX_CON_VER_NON;
        if (webStoreSettingEntity != null) {
            if (webStoreSettingEntity.isWebapiExConFlg()) {
                if (webStoreSettingEntity.isWebapiExConKeyAuthFlg()) {
                    ver = EX_CON_VER_2_0;
                } else {
                    if (webStoreSettingEntity.isWebapiExConPassAuthFlg()) {
                        ver = EX_CON_VER_1_1;
                    } else {
                        ver = EX_CON_VER_1_0;
                    }
                }
            }
        }
        return ver;
    }

    /**
     * <p>
     * value値をレスポンスに設定。
     * </p>
     *
     * @author ｃｃ13611
     *
     * @param paymentResponse 決済共通レスポンス
     * @param key key値
     * @param value value値
     */
    protected void setPaymentResponse(PaymentResponse paymentResponse,
        PaymentResponse.Key key,
        String value) {
        // value値を設定する
        paymentResponse.putValue(key, value);
    }

    /**
     * <p>
     * エラーコードをレスポンスに設定。
     * </p>
     *
     * @author ｃｃ13611
     *
     * @param paymentResponse 決済共通レスポンス
     * @param errorCode エラーコード
     */
    protected void setErrorResponse(PaymentResponse paymentResponse,
        String errorCode) {
        // エラーコードを設定する
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_ERRORID,
            errorCode);
    }

    /**
     * <p>
     * カード番号を暗号化。
     * </p>
     *
     * @author cc13611
     *
     * @param pan カード番号
     * @return 暗号化されたカード番号
     */
    protected String encryptPan(String pan) {

        if (!PaymentValidators.NOT_EMPTY.validate(pan)) {
            return pan;
        }

        // カード番号を暗号化
        return getEncryptUtility().encryptPan(pan);
    }

    /**
     * <p>
     * 暗号化されたカード番号を復号化。
     * </p>
     *
     * @author cC20040
     *
     * @param encryPan 暗号化されたカード番号
     * @return 復号化されたカード番号
     */
    protected String decryptPan(String encryPan) {

        // 暗号化されたデータを復号化
        return getDecryptUtility().decryptPan(encryPan);
    }

    /**
     * <p>
     * 暗号化されたカード番号を復号化。
     * </p>
     *
     * @author cC20040
     *
     * @param encryPan 暗号化されたカード番号
     * @return 復号化されたカード番号
     */
    protected String decryptPanSafeNull(String encryPan) {

        if (encryPan == null) {
            return null;
        }

        // 暗号化されたデータを復号化
        return getDecryptUtility().decryptPan(encryPan);
    }


    /**
     * <p>
     * 暗号化された値を復号化。
     * </p>
     *
     * @author cc13611
     *
     * @param encryVal 暗号化された値
     * @return 復号化された値
     */
    protected String decryptStore(String encryVal) {

        // 暗号化されたデータを復号化
        return getDecryptUtility().decryptStore(encryVal);
    }

    /**
     * <p>
     * 暗号化された値を復号化。
     * </p>
     *
     * @author cc13611
     *
     * @param encryVal 暗号化された値
     * @return 復号化された値
     */
    protected String decryptStoreSafeNull(String encryVal) {

        if (encryVal == null) {
            return null;
        }

        // 暗号化されたデータを復号化
        return decryptStore(encryVal);
    }

    /**
     * <p>
     * 暗号化ユーティリティクラス取得。
     * </p>
     *
     * @author ｃｃ13611
     * @return 暗号化ユーティリティクラス
     */
    protected EncryptUtility getEncryptUtility() {
        if (encryptUtility == null) {
            encryptUtility = new EncryptUtility(getCommonSession(), getClientCompanyUid());
        }
        return encryptUtility;
    }

    /**
     * <p>
     * 復号化ユーティリティクラス取得。
     * </p>
     *
     * @author ｃｃ13611
     * @return 復号化ユーティリティクラス
     */
    protected DecryptUtility getDecryptUtility() {
        if (decryptUtility == null) {
            decryptUtility = new DecryptUtility(getCommonSession(), getClientCompanyUid());
        }
        return decryptUtility;
    }

    /**
     * webStoreSettingEntityを取得する。
     *
     * @author cC19357
     *
     * @return webStoreSettingEntity
     */
    public WebStoreSettingEntity getWebStoreSettingEntity() {
        return webStoreSettingEntity;
    }

    /**<p>非対面取引 をコピーする。</p>
     *
     * @param webDealEntity 非対面取引
     * @return 非対面取引
     */
    protected WebDealEntity copyWebDealEntity(WebDealEntity webDealEntity) {
        WebDealEntity copy = new WebDealEntity();
        copy.setAffiliatedCardEntity(webDealEntity.getAffiliatedCardEntity());
        copy.setAffiliatedCardFlg(webDealEntity.isAffiliatedCardFlg());
        copy.setAffiliatedCardName(webDealEntity.getAffiliatedCardName());
        copy.setAuthSuccessDay(webDealEntity.getAuthSuccessDay());
        copy.setBatchId(webDealEntity.getBatchId());
        copy.setCapReserveDay(webDealEntity.getCapReserveDay());
        copy.setCapSuccessDay(webDealEntity.getCapSuccessDay());
        copy.setCaptureDay(webDealEntity.getCaptureDay());
        copy.setCardNoLast4digits(webDealEntity.getCardNoLast4digits());
        copy.setCardNoMask(webDealEntity.getCardNoMask());
        copy.setCardStatusUid(webDealEntity.getCardStatusUid());
        copy.setCreditCardCoEntity(webDealEntity.getCreditCardCoEntity());
        copy.setCreditCardCoName(webDealEntity.getCreditCardCoName());
        copy.setCreditPaymentTypeUid(webDealEntity.getCreditPaymentTypeUid());
        copy.setDealAmount(webDealEntity.getDealAmount());
        copy.setDealOperationTypeUid(webDealEntity.getDealOperationTypeUid());
        copy.setDealTypeUid(webDealEntity.getDealTypeUid());
        copy.setEci(webDealEntity.getEci());
        copy.setErrorCount(webDealEntity.getErrorCount());
        copy.setExpirationDateMonth(webDealEntity.getExpirationDateMonth());
        copy.setExpirationDateYear(webDealEntity.getExpirationDateYear());
        copy.setFileId(webDealEntity.getFileId());
        copy.setHoldingCardEntity(webDealEntity.getHoldingCardEntity());
        copy.setInQueueFlg(webDealEntity.isInQueueFlg());
        copy.setInstallmentCount(webDealEntity.getInstallmentCount());
        copy.setItemCd(webDealEntity.getItemCd());
        copy.setLastAuthorizationNo(webDealEntity.getLastAuthorizationNo());
        copy.setLastDealModifiedDate(webDealEntity.getLastDealModifiedDate());
        copy.setLastModifiedDate(webDealEntity.getLastModifiedDate());
        copy.setLastOrderNo(webDealEntity.getLastOrderNo());
        copy.setLastPaymentNo(webDealEntity.getLastPaymentNo());
        copy.setLastResultCd(webDealEntity.getLastResultCd());
        copy.setLockFlg(webDealEntity.isLockFlg());
        copy.setMemberStoreCategoryCd(webDealEntity.getMemberStoreCategoryCd());
        copy.setMemberStoreCoCd(webDealEntity.getMemberStoreCoCd());
        copy.setMemberStoreCompanyCd(webDealEntity.getMemberStoreCompanyCd());
        copy.setMemberStoreNo(webDealEntity.getMemberStoreNo());
        copy.setMemberStoreTerminalNo(webDealEntity.getMemberStoreTerminalNo());
        copy.setModifiedDate(webDealEntity.getModifiedDate());
        copy.setModifyUserEntity(webDealEntity.getModifyUserEntity());
        copy.setOperateTypeUid(webDealEntity.getOperateTypeUid());
        copy.setOperationPossibleFlg(webDealEntity.isOperationPossibleFlg());
        copy.setOption1(webDealEntity.getOption1());
        copy.setOption2(webDealEntity.getOption2());
        copy.setOption3(webDealEntity.getOption3());
        copy.setOrderNo(webDealEntity.getOrderNo());
        copy.setPares(webDealEntity.getPares());
        copy.setPayLinkUniqueNo(webDealEntity.getPayLinkUniqueNo());
        copy.setPaymentTypeUid(webDealEntity.getPaymentTypeUid());
        copy.setPaymentWayUid(webDealEntity.getPaymentWayUid());
        copy.setPosDataCd(webDealEntity.getPosDataCd());
        copy.setPosReceiptNo(webDealEntity.getPosReceiptNo());
        copy.setReceiptDate(webDealEntity.getReceiptDate());
        copy.setRegisteredDate(webDealEntity.getRegisteredDate());
        copy.setRegisterUserEntity(webDealEntity.getRegisterUserEntity());
        copy.setResultType(webDealEntity.isResultType());
        copy.setStoreEntity(webDealEntity.getStoreEntity());
        copy.setStoreId(webDealEntity.getStoreId());
        copy.setTerminalEntity(webDealEntity.getTerminalEntity());
        copy.setVeres(webDealEntity.getVeres());
        copy.setWebDealResultStatusUid(webDealEntity.getWebDealResultStatusUid());
        copy.setWebDealStatusUid(webDealEntity.getWebDealStatusUid());
        copy.setWebDealUid(webDealEntity.getWebDealUid());
        return copy;
    }

    /**<p>支払区分をDBに登録可能な値に変換する。</p>
     *
     * @param paymode 支払区分
     * @return 支払区分
     */
    protected Integer getSafePaymode(String  paymode) {
        Integer zero = 0;
        Integer safePaymode = DBUtility.getSafeInteger(paymode, PaymentValidators.Credit.PAYMODE);
        if (safePaymode.toString().equals(zero.toString())) {
            return CreditPaymentType.LUMP.getUid();
        }
        return safePaymode;
    }

    /**<p>カード番号をDBに登録可能な値に変換する。</p>
     *
     * @param pan カード番号
     * @return カード番号
     */
    protected String getSafePan(String pan) {
        String sPan = DBUtility.getSafeString(pan, PaymentValidators.Credit.PAN);
        if (sPan.isEmpty()) {
            return null;
        }
        return sPan;
    }

    /**
     * storeEntityを取得する。
     *
     * @author cC19357
     *
     * @return storeEntity
     */
    public StoreEntity getStoreEntity() {
        return storeEntity;
    }

    /**
     * departmentEntityを取得する。
     *
     * @author cC19357
     *
     * @return departmentEntity
     */
    public DepartmentEntity getDepartmentEntity() {
        return departmentEntity;
    }

    /**
     * clientCompanyEntityを取得する。
     *
     * @author cC19357
     *
     * @return clientCompanyEntity
     */
    public ClientCompanyEntity getClientCompanyEntity() {
        return clientCompanyEntity;
    }

    /**
     * terminalEntityを取得する。
     *
     * @author cC19357
     *
     * @return terminalEntity
     */
    public TerminalEntity getTerminalEntity() {
        return terminalEntity;
    }

    /**
     * creditTerminalEntityを取得する。
     *
     * @author cC19357
     *
     * @return creditTerminalEntity
     */
    public CreditTerminalEntity getCreditTerminalEntity() {
        return creditTerminalEntity;
    }
}

package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit;

import jp.co.dnp.pssgw.payment.core.db.dao.tenant.KeepCardDao;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.KeepCardEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.util.CertificationCode;

import org.hibernate.HibernateException;

/**
 * <p>
 * 非対面（カード操作）クレジット決済ロジッククラス。
 * </p>
 *
 * @author cC20040
 */
public abstract class PaymentLogicWebCardManagementCredit extends
    PaymentLogicWebCredit {

    /** ロガー. */
    private PaymentLogger logger = PaymentLogger.getLogger(getClass());

    private KeepCardDao keepCardDao = null;

    /**
     * ハイフン削除済カード番号.
     * 非対面決済手段層では決済共通リクエストのカード番号は直接参照しない
     */
    private String editCardNo;

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author cC20040
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicWebCardManagementCredit(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * 決済共通レスポンス情報（レスポンスの空文字初期化）の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected abstract void initPaymentResponseEmpty(PaymentResponse paymentResponse);

    /**
     * <p>
     * 非対面（カード操作）クレジット決済共通ロジック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    @Override
    public PaymentResponse execute(PaymentRequest paymentRequest) throws PaymentException {

        PaymentResponse paymentResponse = new PaymentResponse();
        try {
            try {
                logger.info(START_LOGIC_MESSAGE + getClass().getSimpleName());

                // 決済共通レスポンス情報（レスポンスの空文字初期化）の設定。
                initPaymentResponseEmpty(paymentResponse);

                // OL踏襲カード番号ハイフン削除編集
                String cardNo = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
                if (PaymentValidators.NOT_EMPTY.validate(cardNo)) {
                    editCardNo = cardNo.replace("-", "");
                }

                // 店舗情報の存在・状態チェック
                // 例外：
                // ・店舗IDが存在しない。
                // ・店舗の店舗状態は有効になっていない。
                // ・所属の所属状態は使用中になっていない。
                // ・契約企業の契約企業状態は使用中になっていない。
                // ・端末の端末状態は使用中になっていない。
                // ・現在日付は端末の利用開始日、利用終了日の範囲以外場合。
                // ・現在日付はクレジット端末の利用開始日、利用終了日の範囲以外場合。
                findStoreByShopIDAndCheck(paymentRequest);

                // Hibernateのテナントスキーマ用Session用契約企業UIDをセットする
                setClientCompanyUid();

                // ■EX接続の許可チェック、お預かり機能利用許可チェック、カード認証チェック
                // 指定店舗がEX接続利用ありになっていない。（EX接続なし、1.0、1.1はエラー）
                // ・(SPE01003)カード情報お預かり機能の使用が許可されていない
                // (CDE00101)入力されたカード認証ハッシュの認証が失敗する。
                // カード認証ハッシュを計算し、入力情報（カード認証ハッシュ）と一致するか確認する
                checkKeepCard(paymentRequest);

                // リクエスト情報の入力チェック
                validateParam(paymentRequest);

                // ロジックコア実行
                executeLogic(paymentRequest, paymentResponse);

            } catch (HibernateException he) {
                throw new PaymentException(getDbErrorCd(), he);
            }
        } catch (PaymentException pe) {
            // トレースログ
            logger.log(pe);

            // エラーレスポンス
            setErrorResponse(paymentResponse, pe.getErrorCode());
        } finally {
            logger.info(END_LOGIC_MESSAGE + getClass().getSimpleName());

            // 決済共通レスポンス情報（必須項目）の設定
            initPaymentResponse(paymentRequest, paymentResponse);
        }
        return paymentResponse;
    }

    /**
     * <p>
     * クレジット決済ロジックコア。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected abstract void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException;

    /**
     * <p>
     * 入力パラメータチェック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 入力パラメータチェックエラー
     */
    protected abstract void validateParam(PaymentRequest paymentRequest) throws PaymentException;

    /**<p>
     * DBエラーコードの取得。
     * </p>
     *
     * @return DBエラーコード
     */
    protected abstract String getDbErrorCd();

    /**
     * <p>
     * EX接続の許可チェック、お預かり機能利用許可チェック、 カード認証を行う。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void checkKeepCard(PaymentRequest paymentRequest) throws PaymentException {

        String shopId = paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID);
        String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);
        String cardGuara = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDGUARA);
        String exConnectKey;

        // EX接続の許可チェック
        String ver = getExConVersion();
        // EX接続バージョンが”EX接続なし”、”EX接続バージョン1.0”、”EX接続バージョン1.1”の場合
        if (ver.equals(EX_CON_VER_NON) || ver.equals(EX_CON_VER_1_0)
            || ver.equals(EX_CON_VER_1_1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01001);
        }

        // お預かり機能利用許可チェック
        if (!getWebStoreSettingEntity().isKeepCardUseFlg()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01003);
        }

        exConnectKey = decryptStoreSafeNull(getWebStoreSettingEntity().getWebapiExConKey());
        CertificationCode certificationCode = new CertificationCode(shopId);
        // カード認証
        if (!certificationCode.checkCardGuara(cardId, exConnectKey, cardGuara)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE00101);
        }
    }

    /**
     * <p>
     * お預かりカード情報を取得する。
     * </p>
     *
     * @author cC20040
     *
     * @param cardId カードID
     * @return お預かりカード情報
     */
    protected KeepCardEntity findKeepCardByCardIDOnly(String cardId) {

        if (keepCardDao == null) {
            keepCardDao = new KeepCardDao(getTenantSession());
        }
        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity keepCardEntity = keepCardDao.findKeepCardByCardIDOnly(cardId);
        return keepCardEntity;
    }

    /**
     * <p>
     * お預かりカード情報を取得する。
     * </p>
     *
     * @author cC20040
     *
     * @param cardHolderId カードホルダID
     * @param cardNoEncryption 暗号化されたカード番号
     * @return お預かりカード情報
     */
    protected KeepCardEntity findKeepCardByCardHolderIdAndPan(String cardHolderId,
        String cardNoEncryption) {

        if (keepCardDao == null) {
            keepCardDao = new KeepCardDao(getTenantSession());
        }
        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity keepCardEntity = keepCardDao.findKeepCardByCardHolderIdAndPanOnly(cardHolderId,
            cardNoEncryption);
        return keepCardEntity;
    }

    /**
     * keepCardDaoを取得する。
     *
     * @author cC20040
     *
     * @return keepCardDao お預かりカード
     */
    public KeepCardDao getKeepCardDao() {
        return keepCardDao;
    }

    /**
     * <p>
     * カード番号を暗号化。
     * </p>
     *
     * @author cC20040
     *
     * @param pan 暗号化するカード番号
     * @return 暗号化されたカード番号
     */
    protected String getEncryptPan(String pan) {
        // カード番号（暗号化）
        EncryptUtility encryptUtility = new EncryptUtility(getCommonSession(),
            getClientCompanyUid());
        return encryptUtility.encryptPan(pan);
    }

    /**
     * ハイフン削除済カード番号を取得する。
     *
     * @return editCardNo
     */
    public String getEditCardNo() {
        return editCardNo;
    }

    /**
     * <p>
     * 決済共通レスポンス情報（必須項目）の設定。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {
        // 決済共通レスポンス情報（必須項目）の設定
        // 店舗ID
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID))) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_SHOPID,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID));
        }
    }
}


package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.impl;

import java.util.Date;

import jp.co.dnp.pssgw.payment.core.db.entity.tenant.KeepCardEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.CardNoUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.formatter.StringFormatter;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CardStatus;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.PaymentLogicWebCardManagementCredit;

import org.apache.commons.lang.StringUtils;
import org.hibernate.HibernateException;

/**
 * <p>
 * クレジットカード番号登録ロジック実装。
 * </p>
 *
 * @author cC20040
 */
public final class PaymentLogicCreditCardAddImpl extends
    PaymentLogicWebCardManagementCredit {

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author cC20040
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicCreditCardAddImpl(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    @Override
    protected String getDbErrorCd() {
        return PaymentErrorCode.Credit.ERR_CARD_ADD_DB_ERROR;
    }

    @Override
    protected void initPaymentResponseEmpty(PaymentResponse paymentResponse) {
        // 決済共通レスポンスに空文字を設定
        // OrderLine互換で、「項目名=」のみ返却する必要がある。
        // 店舗ID
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_SHOPID,
            StringUtils.EMPTY);
        // 加盟店契約会社コード
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_RECVCOCODE,
            StringUtils.EMPTY);
        // カードID
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDID,
            StringUtils.EMPTY);
        // カードホルダーID
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDHOLDERID,
            StringUtils.EMPTY);
        // カード番号（一部）
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_MASKEDPAN,
            StringUtils.EMPTY);
        // 有効期限（月）
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDEXPIRY1,
            StringUtils.EMPTY);
        // 有効期限（年）
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDEXPIRY2,
            StringUtils.EMPTY);
        // カード状態
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDSTATUS,
            StringUtils.EMPTY);
        // 新エラーコード
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_ERRORID,
            StringUtils.EMPTY);
    }

    @Override
    protected void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {

        try {
            // カード情報の制約チェック
            // ・(CDE02005)入力されたカードIDがシステム登録済みのカードID（削除ステータスではない）と一致している。
            // ・(CDE02008)入力値がシステム登録済みのカードホルダーID、カード番号、有効期限と一致している。
            // ・(CDE02009)入力値がシステム登録済みのカードホルダーID、カード番号と一致し、かつシステム登録済みの有効期限よりも入力値の方が新しい。
            // ・(CDE02010)入力値がシステム登録済みのカードホルダーID、カード番号と一致し、かつシステム登録済みの有効期限よりも入力値の方が古い。
            // ・(CDE02017)カード再登録時に、指定されたカードホルダーIDが一致していない。
            checkAddKeepCard(paymentRequest, paymentResponse);

            // ■2-4.登録もしくは更新
            // 新規カード登録か、カード再登録かどうか確認
            // ※カードIDが重複および削除ステータスの場合、カード再登録する。
            executeAddKeepCard(paymentRequest);

            // 決済共通リクエストからカードIDを取得
            String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);

            // 登録されたお預かり情報を取得する
            KeepCardEntity keepCardEntity = findKeepCardByCardIDOnly(cardId);

            // [出力情報：正常時]
            // 検索結果をレスポンスに格納
            setResponse(paymentResponse, keepCardEntity);

            // ERRORID：「正常終了コード」
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_ERRORID,
                PaymentErrorCode.Credit.OL_SUCCESS);

        } catch (PaymentException pe) {
            throw pe;
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CARD_ADD_DB_ERROR, he);
        }
    }

    /**
     * <p>
     * 入力パラメータチェック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    @Override
    protected void validateParam(PaymentRequest paymentRequest) throws PaymentException {

        String cardID = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);
        // 決済共通リクエスト.カードIDが未入力である場合
        if (!PaymentValidators.NOT_EMPTY.validate(cardID)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02013);
        }

        // 決済共通リクエスト.カードIDの桁数が範囲外であり、または属性が想定外である場合
        if (!PaymentValidators.Credit.CARDID.validate(cardID)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE01001);
        }

        String cardHolderID = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDHOLDERID);
        // 決済共通リクエスト.カードホルダーIDが未入力である場合
        if (!PaymentValidators.NOT_EMPTY.validate(cardHolderID)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02018);
        }

        // 決済共通リクエスト.カードホルダーIDの桁数が範囲外であり、または属性が想定外である場合
        if (!PaymentValidators.Credit.CARDHOLDERID.validate(cardHolderID)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE01002);
        }

        String pan = getEditCardNo();
        // 決済共通リクエスト.カード番号が未入力である場合
        if (!PaymentValidators.NOT_EMPTY.validate(pan)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02014);
        }

        // 決済共通リクエスト.カード番号の桁数が範囲外であり、または属性が想定外である場合
        if (!PaymentValidators.Credit.PAN.validate(pan)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01102);
        }

        String cardExpiry1 = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1);
        // 決済共通リクエスト.有効期限 月が未入力である場合
        if (!PaymentValidators.NOT_EMPTY.validate(cardExpiry1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02015);
        }

        // 決済共通リクエスト.有効期限 月の桁数が範囲外であり、または属性が想定外である場合
        // <決済共通リクエスト.有効期限（月）>が以下の定義値以外の場合 01, 02, 03, 04, 05, 06, 07, 08, 09,
        // 10, 11, 12
        if (!PaymentValidators.Credit.CARDEXPIRY1.validate(cardExpiry1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01104);
        }

        String cardExpiry2 = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2);
        // 決済共通リクエスト.有効期限 年が未入力である場合
        if (!PaymentValidators.NOT_EMPTY.validate(cardExpiry2)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02016);
        }

        // 決済共通リクエスト.有効期限 年の桁数が範囲外であり、または属性が想定外である場合
        if (!PaymentValidators.Credit.CARDEXPIRY2.validate(cardExpiry2)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_DLE01103);
        }

    }

    /**
     * <p>
     * カード登録のお預かりカードをチェックする。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected void checkAddKeepCard(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {

        // 決済共通リクエストからカードIDを取得
        String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);

        // 決済共通リクエストからカードホルダーIDを取得
        String cardHolderId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDHOLDERID);

        // ハイフン削除済みカード番号を取得
        String pan = getEditCardNo();

        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity keepCardEntity = findKeepCardByCardIDOnly(cardId);

        // 取得件数が1件の場合
        if (keepCardEntity != null) {

            if (!cardHolderId.equals(keepCardEntity.getKeepCardHolderId())) {
                // ・カード再登録時に、指定されたカードホルダーIDが一致していない。
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02017);
            }

            if (CardStatus.REMOVED.getUid() != keepCardEntity.getCardStatusUid()) {

                setResponse(paymentResponse, keepCardEntity);
                // ・カード再登録時に、指定されたカードホルダーIDが一致していない。
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02005);
            }
        }

        // データを暗号化
        String cardNoEncryption = getEncryptPan(pan);

        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity duplicateKeepCardEntity = findKeepCardByCardHolderIdAndPan(cardHolderId,
            cardNoEncryption);

        if (duplicateKeepCardEntity != null) {

            // 決済共通リクエストか有効期限 月を取得
            String expiryYear = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2);
            // 決済共通リクエストから有効期限 年を取得
            String expiryMonth = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1);

            Integer inputExpiryYearMonth = Integer.parseInt(expiryYear + expiryMonth);

            String dbExpiryYear = duplicateKeepCardEntity.getExpirationDateYear();
            String dbExpiryMonth = duplicateKeepCardEntity.getExpirationDateMonth();
            Integer dbExpiryYearMonth = Integer.parseInt(dbExpiryYear + dbExpiryMonth);

            if (inputExpiryYearMonth.compareTo(dbExpiryYearMonth) == 0) {
                // ・入力値がシステム登録済みのカードホルダーID、カード番号、有効期限と一致している。
                setResponse(paymentResponse, duplicateKeepCardEntity);
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02008);

            } else if (inputExpiryYearMonth.compareTo(dbExpiryYearMonth) == 1) {
                // ・入力値がシステム登録済みカードホルダーID、カード番号と一致し、かつシステム登録済みの有効期限よりも入力値の方が新しい。
                setResponse(paymentResponse, duplicateKeepCardEntity);
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02009);

            } else {
                // ・入力値がシステム登録済みのカードホルダーID、カード番号と一致し、かつシステム登録済みの有効期限よりも入力値の方が古い。
                setResponse(paymentResponse, duplicateKeepCardEntity);
                throw new PaymentException(PaymentErrorCode.Credit.OL_CDE02010);
            }

        }
    }

    /**
     * <p>
     * 新規カード登録か、カード再登録。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     */
    protected void executeAddKeepCard(PaymentRequest paymentRequest) {

        try {
            // 決済共通リクエストからカードIDを取得
            String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);

            // 決済共通リクエストからカードホルダーIDを取得
            String cardHolderId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDHOLDERID);

            // ハイフン削除済みカード番号を取得
            String pan = getEditCardNo();

            // 決済共通リクエストから有効期限 年を取得
            String expiryYear = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2);

            // 決済共通リクエストから有効期限 月を取得
            String expiryMonth = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1);

            // 決済共通リクエストから決済手段を取得
            Integer payMentMeans = Integer.parseInt(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAYMENTMEANS));

            // DBからカードIDをキーにお預かり情報を取得する
            KeepCardEntity keepCardEntity = findKeepCardByCardIDOnly(cardId);

            // トランザクション処理の開始
            beginTenantTransaction();

            // 取得件数が1件の場合
            if (keepCardEntity != null) {

                if (CardStatus.REMOVED.getUid() == keepCardEntity.getCardStatusUid()) {

                    Date now = DateUtility.getCurrentDate();
                    keepCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(pan));
                    keepCardEntity.setCardNoEncryption(getEncryptPan(pan));
                    keepCardEntity.setExpirationDateYear(expiryYear);
                    keepCardEntity.setExpirationDateMonth(expiryMonth);
                    keepCardEntity.setCardModifiedDate(now);
                    keepCardEntity.setCardStatusUid(CardStatus.AVAILABLE.getUid());
                    keepCardEntity.setModifiedDate(now);
                    keepCardEntity.setModifyUserEntity(getClientCompanyUser());
                    keepCardEntity.setRemovedDate(null);
                    keepCardEntity.setRemoveUserEntity(null);
                    keepCardEntity.setRemovedUid(0);

                    getKeepCardDao().update(keepCardEntity);

                }
            } else {

                KeepCardEntity insertKeepCardEntity = new KeepCardEntity();
                Date now = DateUtility.getCurrentDate();
                insertKeepCardEntity.setCardId(cardId);
                insertKeepCardEntity.setKeepCardHolderId(cardHolderId);
                insertKeepCardEntity.setCardNoMask(CardNoUtility.maskWithoutFirst2Last4(pan));
                insertKeepCardEntity.setCardNoEncryption(getEncryptPan(pan));
                insertKeepCardEntity.setExpirationDateYear(expiryYear);
                insertKeepCardEntity.setExpirationDateMonth(expiryMonth);
                insertKeepCardEntity.setCardModifiedDate(now);
                insertKeepCardEntity.setPaymentWayUid(payMentMeans);
                insertKeepCardEntity.setCardStatusUid(CardStatus.AVAILABLE.getUid());
                insertKeepCardEntity.setRegisteredDate(now);
                insertKeepCardEntity.setRegisterUserEntity(getClientCompanyUser());
                insertKeepCardEntity.setModifiedDate(now);
                insertKeepCardEntity.setModifyUserEntity(getClientCompanyUser());
                insertKeepCardEntity.setRemovedDate(null);
                insertKeepCardEntity.setRemoveUserEntity(null);
                insertKeepCardEntity.setRemovedUid(0);
                getKeepCardDao().insert(insertKeepCardEntity);
            }

            commitTenantTransaction();

        } finally {
            rollbackTenantTransaction();
        }
    }

    /**
     * <p>
     * 取得したお預かり情報からレスポンスの各項目に代入する。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentResponse 決済共通レスポンス
     * @param keepCardEntity お預かりカード情報
     */
    protected void setResponse(PaymentResponse paymentResponse,
        KeepCardEntity keepCardEntity) {
        // CARDID：「お預かりカード.カードID」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDID,
            keepCardEntity.getCardId());

        // CARDHOLDERID：「お預かりカード.カードホルダーID」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDHOLDERID,
            keepCardEntity.getKeepCardHolderId());

        // MASKEDPAN：「お預かりカード.カード番号（一部）」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_MASKEDPAN,
            StringFormatter.nullToEmpty(keepCardEntity.getCardNoMask()));

        // CARDEXPIRY1：「お預かりカード.有効期限（月）」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDEXPIRY1,
            StringFormatter.nullToEmpty(keepCardEntity.getExpirationDateMonth()));

        // CARDEXPIRY2：「お預かりカード.有効期限（年）」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDEXPIRY2,
            StringFormatter.nullToEmpty(keepCardEntity.getExpirationDateYear()));

        // 加盟店契約会社コード(RECVCOCODE)：「""」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_RECVCOCODE,
            StringUtils.EMPTY);

        // CARDSTATUS：「お預かりカード->カード状態」
        setPaymentResponse(paymentResponse,
            PaymentResponse.Keys.Credit.WEB_CARDSTATUS,
            String.valueOf((keepCardEntity.getCardStatusUid())));

    }
}
