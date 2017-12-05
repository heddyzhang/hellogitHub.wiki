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
