  package jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity;

import java.io.Serializable;
import java.util.List;

import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlElement;
import javax.xml.bind.annotation.XmlElementWrapper;
import javax.xml.bind.annotation.XmlRootElement;
import javax.xml.bind.annotation.XmlType;

import jp.co.dnp.wallet.api.core.logic.resparam.xmlentity.WalletApiResXmlEntity;

/**
 * カードサービス情報取得レスポンスエンティテイ
 */
@XmlAccessorType(XmlAccessType.FIELD)
@XmlRootElement(name = "response")
public class GetUseInfoLogicResXmlEntity extends WalletApiResXmlEntity {

    /**
     * serialVersionUID
     */
    private static final long serialVersionUID = 1L;

    /**
     * 結果内容
     */
    @XmlElement(name = "responseContext")
    private ResponseContextXmlEntity responseContextXmlEntity;

    /**
     * @return responseContextXmlEntity
     */
    public final ResponseContextXmlEntity getResponseContextXmlEntity() {
        return responseContextXmlEntity;
    }

    /**
     * @param responseContextXmlEntity セットする responseContextXmlEntity
     */
    public final void setResponseContextXmlEntity(
            final ResponseContextXmlEntity responseContextXmlEntity) {
        this.responseContextXmlEntity = responseContextXmlEntity;
    }

    /**
     * 結果内容
     */
    @XmlAccessorType(XmlAccessType.FIELD)
    @XmlType(name = "", propOrder = { "registerInfoItemList" })
    public static class ResponseContextXmlEntity implements Serializable {

        /**
         * serialVersionUID
         */
        private static final long serialVersionUID = 1L;

        /** 登録情報リスト */
        @XmlElementWrapper(name = "registerInfoItemList")
        @XmlElement(name = "registerInfoItem")
        private List<RegisterInfoItem> registerInfoItemList;

        /**
         * @return registerInfoItemList
         */
        public final List<RegisterInfoItem> getRegisterInfoItemList() {
            return registerInfoItemList;
        }

        /**
         * @param registerInfoItemList セットする registerInfoItemList
         */
        public final void setRegisterInfoItemList(
                List<RegisterInfoItem> registerInfoItemList) {
            this.registerInfoItemList = registerInfoItemList;
        }

        /**
         * 登録情報
         */
        @XmlAccessorType(XmlAccessType.FIELD)
        @XmlType(name = "", propOrder = { "itemId", "registerContents" })
        public static class RegisterInfoItem implements Serializable {

            /**
             * serialVersionUID
             */
            private static final long serialVersionUID = 1L;

            /** 項目ID */
            @XmlElement
            private String itemId;

            /** 登録内容 */
            @XmlElement
            private String registerContents;

            /**
             * @return itemId
             */
            public final String getItemId() {
                return itemId;
            }

            /**
             * @param itemId セットする itemId
             */
            public final void setItemId(String itemId) {
                this.itemId = itemId;
            }

            /**
             * @return registerContents
             */
            public final String getRegisterContents() {
                return registerContents;
            }

            /**
             * @param registerContents セットする registerContents
             */
            public final void setRegisterContents(String registerContents) {
                this.registerContents = registerContents;
            }
        }
    }
}

package jp.co.dnp.wallet.api.core.logic.resparam.xmlentity;

import java.io.Serializable;

import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlElement;

/**
 * WalletAPIの結果クラス
 * 
 * @author cc15312
 */
@XmlAccessorType(XmlAccessType.FIELD)
public abstract class WalletApiResXmlEntity implements Serializable {

    /** レスポンス共通タグエンティテイ */
    @XmlElement(name = "result")
    private ResultXmlEntity resultXmlEntity;

    /**
     * レスポンス共通を取得する。
     * 
     * @return レスポンス共通
     */
    public final ResultXmlEntity getResultXmlEntity() {
        return resultXmlEntity;
    }

    /**
     * レスポンス共通を設定する。
     * 
     * @param resultXmlEntity レスポンス共通
     */
    public final void setResultXmlEntity(final ResultXmlEntity resultXmlEntity) {
        this.resultXmlEntity = resultXmlEntity;
    }
}

package jp.co.dnp.wallet.api.service.virtualdebit.logic;

import java.sql.Timestamp;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.hibernate.HibernateException;

import jp.co.dnp.wallet.api.base.code.PlaceHolder;
import jp.co.dnp.wallet.api.base.logic.resparam.BaseApiLogicRes;
import jp.co.dnp.wallet.api.core.code.EncryptionActionType;
import jp.co.dnp.wallet.api.core.code.EncryptionResult;
import jp.co.dnp.wallet.api.core.code.InsertExternalServiceApiCallHistResult;
import jp.co.dnp.wallet.api.core.code.MessageCode;
import jp.co.dnp.wallet.api.core.code.ProcResult;
import jp.co.dnp.wallet.api.core.code.ResultCode;
import jp.co.dnp.wallet.api.core.domain.dao.UserServiceDao;
import jp.co.dnp.wallet.api.core.domain.database.HibernateManager;
import jp.co.dnp.wallet.api.core.domain.database.IHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateConnection;
import jp.co.dnp.wallet.api.core.domain.database.PublicHibernateTransaction;
import jp.co.dnp.wallet.api.core.domain.entity.UserServiceEntity;
import jp.co.dnp.wallet.api.core.dto.ApiError;
import jp.co.dnp.wallet.api.core.lang.ApiException;
import jp.co.dnp.wallet.api.core.lang.DataException;
import jp.co.dnp.wallet.api.core.lang.DnpApiLogicException;
import jp.co.dnp.wallet.api.core.lang.ExternalServiceException;
import jp.co.dnp.wallet.api.core.lang.FatalException;
import jp.co.dnp.wallet.api.core.lang.SystemException;
import jp.co.dnp.wallet.api.core.lang.UtilityException;
import jp.co.dnp.wallet.api.core.logic.ILogicRes;
import jp.co.dnp.wallet.api.core.logic.resparam.xmlentity.ResultXmlEntity;
import jp.co.dnp.wallet.api.core.setting.ApplicationConfig;
import jp.co.dnp.wallet.api.core.setting.SettingProperty;
import jp.co.dnp.wallet.api.core.utility.DateUtility;
import jp.co.dnp.wallet.api.core.utility.WalletApiCoreUtility;
import jp.co.dnp.wallet.api.core.utility.logger.ApplicationLogger;
import jp.co.dnp.wallet.api.mizuho.core.code.MizuhoPlaceHolder;
import jp.co.dnp.wallet.api.mizuho.core.code.Serivce31801ExternalSystemErrorcodeErrorType;
import jp.co.dnp.wallet.api.mizuho.core.code.Service31801ApiSeqId;
import jp.co.dnp.wallet.api.mizuho.core.code.ServiceId;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801ExternalServiceSettingDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801ExternalSystemDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801ExternalSystemErrorcodeDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.dao.Service31801UserDao;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801ExternalServiceSettingEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801ExternalSystemEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801ExternalSystemErrorcodeEntity;
import jp.co.dnp.wallet.api.mizuho.core.domain.entity.Service31801UserEntity;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.CallJocApi;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.code.JocResuldCode;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.dto.JocApiResDto;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.dto.ServerAuthReqDto;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.dto.ServerAuthReqDtoWrapper;
import jp.co.dnp.wallet.api.mizuho.core.external.joc.dto.ServerAuthResDto;
import jp.co.dnp.wallet.api.mizuho.service.core.logic.BaseServiceLogic;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.GetIdResult;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.GetInfoFlg;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiConnectConstant;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitApiId;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitIndexIdCode;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitMessageCode;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitPlaceHolder;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitRequestScope;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.code.VirtualdebitServiceConnectSettingId;
import jp.co.dnp.wallet.api.mizuho.service.virtualdebit.core.utility.VirtualDebitApiUtility;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.reqparam.GetUseInfoLogicReq;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.GetUseInfoLogicRes;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.GetUseInfoLogicResXmlEntity;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.GetUseInfoLogicResXmlEntity.ResponseContextXmlEntity;
import jp.co.dnp.wallet.api.service.virtualdebit.logic.resparam.xmlentity.GetUseInfoLogicResXmlEntity.ResponseContextXmlEntity.RegisterInfoItem;

/**
 * サービス情報取得ロジッククラス<br>
 */
public class GetUseInfoLogic extends BaseServiceLogic {

    /** エラーコード 901 */
    private static final String ERR_CODE_901 = VirtualdebitApiId.API_ID_31801103
            .getId() + ProcResult.ERROR.getCode();

    /** データエラー：外部サービス会員情報取得件数 */
    private static final String ERR_CODE_90118 = ERR_CODE_901 + "18";

    /** データエラー：ID採番情報取得エラー */
    private static final String ERR_CODE_90104 = ERR_CODE_901 + "04";

    /** データエラー：外部サービス接続情報不存在 */
    private static final String ERR_CODE_90105 = ERR_CODE_901 + "05";

    /** データエラー：外部システム情報取得件数 */
    private static final String ERR_CODE_90106 = ERR_CODE_901 + "06";

    /** データエラー：外部システム情報パラメータ取得エラー */
    private static final String ERR_CODE_90107 = ERR_CODE_901 + "07";

    /** データエラー：サービス別会員情報不存在 */
    private static final String ERR_CODE_90115 = ERR_CODE_901 + "15";

    /** データエラー：復号鍵情報取得エラー（口座番号） */
    private static final String ERR_CODE_90108 = ERR_CODE_901 + "08";

    /** データエラー：復号失敗（口座番号） */
    private static final String ERR_CODE_90109 = ERR_CODE_901 + "09";

    /** （トークン生成）外部サービスシステムエラー：オートデビットカードサービス.レスポンス取得エラー（リトライ回数上限） */
    private static final String ERR_CODE_90110 = ERR_CODE_901 + "10";

    /** （トークン生成）業務エラー：外部システムエラーコード該当無し */
    private static final String ERR_CODE_90111 = ERR_CODE_901 + "11";

    /** （トークン生成）業務エラー：外部システムエラーコードマッピングによるレスポンスエラー */
    private static final String ERR_CODE_90112 = ERR_CODE_901 + "12";

    /** （トークン生成）外部サービスシステムエラー：外部システムエラーコードマッピングによるレスポンスエラー */
    private static final String ERR_CODE_90113 = ERR_CODE_901 + "13";

    /** （トークン生成）システムエラー：外部システムエラーコードマッピングによるレスポンスエラー */
    private static final String ERR_CODE_90114 = ERR_CODE_901 + "14";

    /** （トークン生成）汎用エラー：外部サービスAPI呼出履歴の採番情報取得エラー */
    private static final String ERR_CODE_90116 = ERR_CODE_901 + "16";

    /** データエラー：銀行コード取得エラー */
    private static final String ERR_CODE_90117 = ERR_CODE_901 + "17";

    /** 外部サービスAPI呼び出し履歴登録採番情報取得エラー:---04 */
    private static final String ERR_CODE_HYPHEN04 = VirtualdebitApiId.API_ID_31801103
            .getId() + "---04";

    /** 外部サービスAPI呼び出し履歴登録DBエラー:---05 */
    private static final String ERR_CODE_HYPHEN05 = VirtualdebitApiId.API_ID_31801103
            .getId() + "---05";

    /** 外部サービスAPI呼び出し履歴登録システムエラー:---06 */
    private static final String ERR_CODE_HYPHEN06 = VirtualdebitApiId.API_ID_31801103
            .getId() + "---06";

    /**
     * {@inheritDoc}
     */
    protected final void initProc() {
        iLogicRes = new GetUseInfoLogicRes();
        setEntity(new GetUseInfoLogicResXmlEntity());
        setLogger(new ApplicationLogger(this.getClass().getName()));
    }

    @Override
    protected final String getApiId() {
        return VirtualdebitApiId.API_ID_31801103.getId();
    }

    @Override
    protected final String getSepId() {
        return VirtualdebitApiId.API_ID_31801103.getSepId();
    }

    @Override
    protected final String getRequestScope() {
        return VirtualdebitRequestScope.DebitFunction.getCode();
    }

    @Override
    protected final ILogicRes executeMainLogic() throws ApiException {

        BaseApiLogicRes apiRes = (BaseApiLogicRes) getILogicRes();

        // リクエストパラメータ
        GetUseInfoLogicReq inparam = (GetUseInfoLogicReq) getApiReq();

        // [内部I/F 2]外部サービスアクティブ判定
        judgeExternalServiceUse(ServiceId.SERVICE_ID_31801.getId(),
                getAccessTokenInfoEntity().getUserId());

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

            // [DB取得 1]外部サービス会員情報の取得
            UserServiceEntity userServiceEntity = getUserService(connectionPB);

            // [内部I/F 5]処理IDの取得(ID採番)
            String procId = getProcId();

            // [DB取得 4]サービス別会員情報（オートデビットカード）の取得
            String externalServiceUserId = userServiceEntity.getPrimaryKeys()
                    .getExternalServiceUserId();
            Service31801UserEntity service31801UserEntity = getService31801User(
                    connectionPB, externalServiceUserId);

            // [内部I/F 4]口座番号の復号処理
            String decAccount = decryptAccount(
                    service31801UserEntity.getAccountNumber());

            // 銀行コード取得
            String bankCode = getBankCode();

            // レスポンス
            GetUseInfoLogicResXmlEntity resEntity = null;

            // 取得情報指定
            String getInfoFlg = inparam.getGetInfoFlg();

            if (GetInfoFlg.CARD_INFO.getCode().equals(getInfoFlg)) {

                // カード情報(001～008)

                // レスポンス作成
                resEntity = createResponceXmlEntityForCardInfo(
                        service31801UserEntity, bankCode, decAccount);

            } else {

                // カード情報+認証情報(001～009)

                // [処理 1]現在日時を取得 （外部サービスAPI呼出履歴登録用）
                Timestamp currentTime = DateUtility.getCurrentTime();

                // [DB取得 2]外部サービス接続設定（オートデビットカード）の取得
                Service31801ExternalServiceSettingEntity service31801ExternalServiceSettingEntity = getService31801ExternalServiceSetting(
                        connectionPB);

                // [DB取得 3]外部システム情報（オートデビットカード）の取得
                Map<String, String> serviceExternalSystemMap = getService31801ExternalSystem(
                        connectionPB);

                // [外部I/F 1]トークン生成
                String loginKey = callJoc(connectionPB,
                        service31801ExternalServiceSettingEntity,
                        serviceExternalSystemMap, currentTime, procId,
                        service31801UserEntity.getImageNo(), decAccount);

                // レスポンス作成
                resEntity = createResponceXmlEntityForCardInfoAndAuthInfo(
                        service31801UserEntity, bankCode, decAccount, loginKey);
            }

            apiRes.setEntity(resEntity);

            // [処理 99]全体スコープをコミット
            tran.commit();
            tran = null;

        } finally {
            // ロールバック
            if (tran != null) {
                tran.rollback();
            }
        }

        return apiRes;
    }

    /**
     * 外部サービス会員情報の取得
     *
     * @param connection コネクション
     * @return 外部サービス会員情報
     * @throws DataException データエラー例外
     */
    private UserServiceEntity getUserService(
            final IHibernateConnection connection) throws DataException {

        // 外部サービス会員情報取得
        UserServiceDao dao = new UserServiceDao(connection);
        List<UserServiceEntity> list = dao.findByUserIdAndExternalServiceId(
                this.getAccessTokenInfoEntity().getUserId(),
                ServiceId.SERVICE_ID_31801.getId());

        if ((list == null) || list.size() != 1) {

            // 取得件数が1件以外の場合
            throw new DataException(new ApiError(ERR_CODE_90118,
                    MessageCode.E_00000_001_008.getCode()));

        }
        return list.get(0);
    }

    /**
     * 処理IDの採番
     *
     * @throws DataException データエラー例外
     */
    private String getProcId() throws DataException {

        try {
            return VirtualDebitApiUtility
                    .getId(VirtualdebitIndexIdCode.PROC_ID.getCode());

        } catch (UtilityException e) {
            // ID採番情報取得エラー
            if (e.getUtilResponseCode() == GetIdResult.SELECT_ERROR.getCode()) {
                throw new DataException(
                        new ApiError(ERR_CODE_90104,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] {
                                        VirtualdebitPlaceHolder.PH_PROC_ID }),
                        e);

            } else { // システムエラー
                throw new FatalException(e);
            }
        }
    }

    /**
     * サービス別会員情報の取得
     *
     * @param connection コネクション
     * @param externalServiceUserId 外部サービス会員情報ID
     * @return サービス別会員情報
     * @throws DataException データエラー例外
     */
    private final Service31801UserEntity getService31801User(
            final IHibernateConnection connection,
            final String externalServiceUserId) throws DataException {

        Service31801UserDao dao = new Service31801UserDao(connection);
        Service31801UserEntity entity = dao.get(externalServiceUserId);

        if (entity == null) {

            // 取得件数が1件以外の場合
            throw new DataException(new ApiError(ERR_CODE_90115,
                    MessageCode.E_00000_001_008.getCode()));
        }

        return entity;
    }

    /**
     * 口座番号の復号処理
     *
     * @param encAccount 暗号化口座番号
     * @return 復号済み口座番号
     * @throws DataException データエラー例外
     */
    protected final String decryptAccount(final String encAccount)
            throws DataException {

        String decAccount = null;
        try {
            decAccount = WalletApiCoreUtility.encryption(encAccount,
                    EncryptionActionType.DECRYPTION);
        } catch (UtilityException e) {
            // エラー内容判定
            if (e.getUtilResponseCode() == EncryptionResult.KEY_ERROR
                    .getCode()) {
                throw new DataException(
                        new ApiError(ERR_CODE_90108,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] { PlaceHolder.PH_ENC_KEY_INFO }),
                        e.getCause());

            } else if (e.getUtilResponseCode() == EncryptionResult.FATAL
                    .getCode()) {
                throw new DataException(
                        new ApiError(ERR_CODE_90109,
                                MessageCode.E_00000_005_001.getCode(),
                                new Object[] {
                                        VirtualdebitPlaceHolder.PH_ACCOUNT }),
                        e.getCause());
            } else {
                throw new FatalException(e);

            }
        }
        return decAccount;
    }

    /**
     * 銀行コード取得
     *
     * @return 銀行コード
     * @throw DnpApiLogicException データエラー
     */
    private String getBankCode() throws DnpApiLogicException {
        try {
            SettingProperty setting = ApplicationConfig.getSettingProperty();
            return setting.getStringValue(
                    SettingProperty.WALLET_WEB_API_ACCOUNT_BANK_CODE);
        } catch (

        ApiException e) {
            throw new DnpApiLogicException(ProcResult.ERROR.getCode(),
                    new ApiError(ERR_CODE_90117,
                            MessageCode.E_00000_003_003.getCode(),
                            new Object[] { MizuhoPlaceHolder.PH_BANK_CODE }));
        }
    }

    /**
     * 外部サービス接続設定（オートデビットカード）の取得
     *
     * @param connection コネクション
     * @return 外部サービス接続設定情報
     * @throws DataException データエラー例外
     */
    private Service31801ExternalServiceSettingEntity getService31801ExternalServiceSetting(
            final IHibernateConnection connection) throws DataException {

        Service31801ExternalServiceSettingDao dao = new Service31801ExternalServiceSettingDao(
                connection);
        Service31801ExternalServiceSettingEntity entity = dao.get(
                VirtualdebitServiceConnectSettingId.AUTH_AUTO_DEBIT.getCode());

        if (entity == null) {
            // データエラー
            throw new DataException(new ApiError(ERR_CODE_90105,
                    MessageCode.E_00000_001_008.getCode()));
        }

        return entity;
    }

    /**
     * 外部システム情報（オートデビットカード）の取得
     *
     * @param connection コネクション
     * @return 外部システム情報
     * @throws DataException データエラー例外
     */
    private Map<String, String> getService31801ExternalSystem(
            final IHibernateConnection connection) throws DataException {

        Service31801ExternalSystemDao dao = new Service31801ExternalSystemDao(
                connection);
        List<Service31801ExternalSystemEntity> list = dao.findParameter(
                VirtualdebitApiConnectConstant.CONNECTION_TIMEOUT.getConstant(),
                VirtualdebitApiConnectConstant.TIMEOUT.getConstant(),
                VirtualdebitApiConnectConstant.RETRY_COUNT.getConstant(),
                VirtualdebitApiConnectConstant.RETRY_WAITTIME.getConstant(),
                VirtualdebitApiConnectConstant.IMAGE_NUMBER_MASK_BIT
                        .getConstant(),
                VirtualdebitApiConnectConstant.ACCOUNT_NUMBER_MASK_BIT
                        .getConstant());

        if (list.size() != 6) {
            // 取得件数が6件以外の場合
            throw new DataException(new ApiError(ERR_CODE_90106,
                    MessageCode.E_00000_001_008.getCode()));
        }

        String key = null;
        Map<String, String> map = new HashMap<>();
        try {
            for (Service31801ExternalSystemEntity entity : list) {
                key = entity.getParameter();
                if (VirtualdebitApiConnectConstant.CONNECTION_TIMEOUT
                        .getConstant().equals(key)
                        || VirtualdebitApiConnectConstant.TIMEOUT.getConstant()
                                .equals(key)
                        || VirtualdebitApiConnectConstant.RETRY_COUNT
                                .getConstant().equals(key)
                        || VirtualdebitApiConnectConstant.RETRY_WAITTIME
                                .getConstant().equals(key)) {
                    Integer.parseInt(entity.getSettingInfo());
                }

                map.put(key, entity.getSettingInfo());
            }

        } catch (NumberFormatException ne) {
            // 設定値が想定外のデータ型である場合
            throw new DataException(new ApiError(ERR_CODE_90107,
                    MessageCode.E_00000_001_008.getCode()));
        }

        return map;
    }

    /**
     * トークン生成
     *
     * @param connection コネクション
     * @param externalServiceSettingEntity 外部サービス接続設定情報
     * @param serviceExternalSystemMap 外部システム情報
     * @param currentTime 実行時間
     * @param imageNo 申込書イメージ番号
     * @param decAccount 口座番号(下4桁)
     * @return ログインキー
     * @throws ExternalServiceException 外部サービスシステムエラー
     * @throws DataException データエラー
     * @throws DnpApiLogicException 業務エラー
     * @throws SystemException システムエラー
     * @throws UtilityException ユーティリティ例外
     */
    private String callJoc(final IHibernateConnection connection,
            final Service31801ExternalServiceSettingEntity externalServiceSettingEntity,
            final Map<String, String> serviceExternalSystemMap,
            final Timestamp currentTime, final String procId,
            final String imageNo, final String decAccount)
            throws ExternalServiceException, DataException,
            DnpApiLogicException, SystemException, UtilityException {

        JocApiResDto<?> apiResDto = null;
        ServerAuthResDto serverAuthResDto = null;

        // リクエスト作成
        ServerAuthReqDto reqDto = new ServerAuthReqDto();
        // 処理ID
        reqDto.setShrid(DateUtility.formatYYMMDDHHMMSS(currentTime) + procId);
        // 申込書イメージ番号
        reqDto.setMshkmShoImageNo(imageNo);
        // 口座番号(下4桁)
        reqDto.setKozno(decAccount.substring(6));

        // リクエスト設定
        ServerAuthReqDtoWrapper postData = new ServerAuthReqDtoWrapper();
        postData.setServerAuthReqDto(reqDto);

        // APIインスタンス生成
        int connectionTimeout = Integer.parseInt(serviceExternalSystemMap
                .get(VirtualdebitApiConnectConstant.CONNECTION_TIMEOUT
                        .getConstant()));
        int timeout = Integer.parseInt(serviceExternalSystemMap
                .get(VirtualdebitApiConnectConstant.TIMEOUT.getConstant()));
        int retryCount = Integer.parseInt(serviceExternalSystemMap
                .get(VirtualdebitApiConnectConstant.RETRY_COUNT.getConstant()));
        int retryWaittime = Integer.parseInt(serviceExternalSystemMap.get(
                VirtualdebitApiConnectConstant.RETRY_WAITTIME.getConstant()));

        CallJocApi callJocApi = new CallJocApi(
                Service31801ApiSeqId.AUTH_AUTO_DEBIT,
                externalServiceSettingEntity,
                externalServiceSettingEntity.getUrl(),
                CallJocApi.HTTP_METHOD_POST, connectionTimeout, timeout,
                retryCount, retryWaittime);

        try {
            apiResDto = callJocApi.execute(postData,
                    externalServiceSettingEntity);
        } catch (FatalException e) {
            // 外部サービスAPI呼出履歴登録
            insertExternalServiceApiCallHistError(callJocApi.getExecTimestamp(),
                    postData, apiResDto);

            // 外部サービスシステムエラー
            throw new ExternalServiceException(new ApiError(ERR_CODE_90110,
                    VirtualdebitMessageCode.E_31801_103_002.getCode(),
                    new Object[] {
                            Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId() }),
                    e);
        }

        serverAuthResDto = (ServerAuthResDto) apiResDto.getResponse();

        int httpStatusCode = apiResDto.getStatusCode();
        String externalResultCode = serverAuthResDto.getResultCd();

        if (httpStatusCode == 200
                && JocResuldCode.SUCESS.getCode().equals(externalResultCode)) {

            // 正常

            // 外部サービスAPI呼出履歴登録
            insertExternalServiceApiCallHistSuccess(
                    callJocApi.getExecTimestamp(), postData, apiResDto);
            return serverAuthResDto.getLoginKey();

        } else {

            // 異常

            // 外部サービスAPI呼出履歴登録
            insertExternalServiceApiCallHistError(callJocApi.getExecTimestamp(),
                    postData, apiResDto);

            // [DB取得 5]外部システムエラーコード（オートデビットカード）の取得 （処理結果コード変換）
            // 外部システムエラーコードの取得
            Service31801ExternalSystemErrorcodeDao dao = new Service31801ExternalSystemErrorcodeDao(
                    connection);
            List<Service31801ExternalSystemErrorcodeEntity> list = dao
                    .findByErrorCode(externalResultCode);

            if (list == null || list.size() == 0) {

                // 取得件数が0件の場合
                throw new DnpApiLogicException(ProcResult.ERROR.getCode(),
                        new ApiError(ERR_CODE_90111,
                                VirtualdebitMessageCode.E_31801_103_001
                                        .getCode(),
                                new Object[] {
                                        Service31801ApiSeqId.AUTH_AUTO_DEBIT
                                                .getId(),
                                        httpStatusCode, externalResultCode }));
            }

            // 取得件数が1件の場合
            Service31801ExternalSystemErrorcodeEntity entity = list.get(0);

            Serivce31801ExternalSystemErrorcodeErrorType errtype = Serivce31801ExternalSystemErrorcodeErrorType
                    .getTypeBy(entity.getErrorType());

            // 処理結果コード
            String resultCode = entity.getResultCode();

            switch (errtype) {

            case DNP_API_LOGIC_ERROR:
                throw new DnpApiLogicException(resultCode, new ApiError(
                        ERR_CODE_90112,
                        VirtualdebitMessageCode.E_31801_103_001.getCode(),
                        new Object[] {
                                Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId(),
                                httpStatusCode, externalResultCode }));

            case EXTERNAL_SERVICE_ERROR:
                throw new ExternalServiceException(resultCode, new ApiError(
                        ERR_CODE_90113,
                        VirtualdebitMessageCode.E_31801_103_001.getCode(),
                        new Object[] {
                                Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId(),
                                httpStatusCode, externalResultCode }));

            case SYSTEM_ERROR:
                throw new SystemException(resultCode, new ApiError(
                        ERR_CODE_90114,
                        VirtualdebitMessageCode.E_31801_103_001.getCode(),
                        new Object[] {
                                Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId(),
                                httpStatusCode, externalResultCode }));

            default:
                throw new FatalException(
                        "Illegal value (SERVICE_EXTERNAL_SYSTEM_ERRORCODE_TBL.ERROR_TYPE).");
            }
        }

    }

    /**
     * 外部サービスAPI呼出履歴登録
     *
     * @param currentTime 日時
     * @param transactionId トランザクションID
     * @param req リクエスト
     * @param res レスポンス
     * @throws DataException データエラー
     */
    private void insertExternalServiceApiCallHistSuccess(
            final Timestamp currentTime, final ServerAuthReqDtoWrapper req,
            final JocApiResDto<?> res) throws DataException {

        try {
            // [内部I/F 6]外部サービスAPI呼出履歴登録
            WalletApiCoreUtility.insertExternalServiceApiCallHist(
                    ServiceId.SERVICE_ID_31801.getId(), this.getTransactionId(),
                    this.getUserId(), currentTime,
                    Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId(),
                    ResultCode.SUCCESS.getCode(), req.getLogString(),
                    res.getLogString());

            // 外部API登録時にエラーが発生した場合の処理
        } catch (UtilityException ue) {
            // エラー内容判定
            if (ue.getUtilResponseCode() == InsertExternalServiceApiCallHistResult.NUMBERING_ERROR
                    .getCode()) {
                // データエラー：採番情報取得エラー
                throw new DataException(
                        new ApiError(ERR_CODE_90116,
                                MessageCode.E_00000_003_003.getCode(),
                                new Object[] {
                                        MizuhoPlaceHolder.EXTERNAL_SERVICE_ID_NUMBERING_INFO }),
                        ue.getCause());
            } else {
                // Utilの戻り値が想定外
                throw new FatalException(ue);
            }
        }
    }

    /**
     * 外部サービスAPI呼出履歴登録
     *
     * @param currentTime 日時
     * @param req リクエスト
     * @param res レスポンス
     * @throws DataException データエラー
     */
    private void insertExternalServiceApiCallHistError(
            final Timestamp currentTime, final ServerAuthReqDtoWrapper req,
            final JocApiResDto<?> res) throws DataException {

        try {

            String response;
            if (res == null) {
                response = "";
            } else {
                response = res.getLogString();
            }

            // [内部I/F 6]外部サービスAPI呼出履歴登録
            WalletApiCoreUtility.insertExternalServiceApiCallHist(
                    ServiceId.SERVICE_ID_31801.getId(), this.getTransactionId(),
                    this.getUserId(), currentTime,
                    Service31801ApiSeqId.AUTH_AUTO_DEBIT.getId(),
                    ResultCode.ERROR.getCode(), req.getLogString(), response);

            // 外部API登録時にエラーが発生した場合の処理
        } catch (UtilityException ue) {
            getLogger().fatal(ERR_CODE_HYPHEN04, "", ue);
        } catch (HibernateException he) {
            getLogger().fatal(ERR_CODE_HYPHEN05, "", he);
        } catch (FatalException e) {
            getLogger().fatal(ERR_CODE_HYPHEN06, "", e);
        }
    }

    /**
     * レスポンス用XML作成
     *
     * @param service31801UserEntity 外部サービス別会員情報
     * @param bankCod 銀行コード
     * @param decAccount 復号済み口座
     * @return ReleaseUseInfoLogicResXmlEntity レスポンス
     */
    private GetUseInfoLogicResXmlEntity createResponceXmlEntityForCardInfo(
            Service31801UserEntity service31801UserEntity, String bankCod,
            String decAccount) {

        // 共通レスポンス部分作成
        return createResponceXmlEntityForCommon(service31801UserEntity, bankCod,
                decAccount);

    }

    /**
     * レスポンス用XML作成
     *
     * @param service31801UserEntity 外部サービス別会員情報
     * @param bankCod 銀行コード
     * @param decAccount 復号済み口座
     * @param onetimeLoginKey ワンタイムログインキー
     * @return ReleaseUseInfoLogicResXmlEntity レスポンス
     */
    private GetUseInfoLogicResXmlEntity createResponceXmlEntityForCardInfoAndAuthInfo(
            Service31801UserEntity service31801UserEntity, String bankCod,
            String decAccount, String loginKey) {

        // 共通レスポンス部分作成

        GetUseInfoLogicResXmlEntity getUseInfoLogicResXmlEntity = createResponceXmlEntityForCommon(
                service31801UserEntity, bankCod, decAccount);

        List<RegisterInfoItem> registerInfoItemList = getUseInfoLogicResXmlEntity
                .getResponseContextXmlEntity().getRegisterInfoItemList();

        //
        RegisterInfoItem registerInfoItem = new RegisterInfoItem();
        registerInfoItem.setItemId("009");
        registerInfoItem.setRegisterContents(loginKey);

        registerInfoItemList.add(registerInfoItem);

        return getUseInfoLogicResXmlEntity;
    }

    /**
     * レスポンス用XML作成
     *
     * @param service31801UserEntity 外部サービス別会員情報
     * @param bankCod 銀行コード
     * @param decAccount 復号済み口座
     * @return ReleaseUseInfoLogicResXmlEntity レスポンス
     */
    private GetUseInfoLogicResXmlEntity createResponceXmlEntityForCommon(
            Service31801UserEntity service31801UserEntity, String bankCode,
            String decAccount) {

        // レスポンス
        GetUseInfoLogicResXmlEntity getUseInfoLogicResXmlEntity = new GetUseInfoLogicResXmlEntity();

        // 処理結果
        ResultXmlEntity resultXmlEntity = new ResultXmlEntity();
        resultXmlEntity.setCode(ProcResult.SUCCESS.getCode());
        getUseInfoLogicResXmlEntity.setResultXmlEntity(resultXmlEntity);

        // 利用情報取得結果
        ResponseContextXmlEntity responseContextXmlEntity = new ResponseContextXmlEntity();

        // 登録情報リスト
        List<RegisterInfoItem> registerInfoItemList = new ArrayList<>();

        String[][] items = {
                // 設定日時
                { "001", DateUtility.formatYYMMDDHHMMSS(
                        service31801UserEntity.getConfDate()) },
                // カード番号下桁(FPAN)
                { "002", service31801UserEntity.getCardNo() },
                // 申込書イメージ番号
                { "003", service31801UserEntity.getImageNo() },
                // 銀行コード
                { "004", bankCode },
                // 預金種目区分
                { "005", String.valueOf(
                        service31801UserEntity.getDepositLinesKind()) },
                // 支店コード
                { "006", service31801UserEntity.getBranchCode() },
                // 支店名
                { "007", service31801UserEntity.getBranchName() },
                // 口座番号
                { "008", decAccount } };

        for (String[] item : items) {
            // 登録情報
            RegisterInfoItem registerInfoItem = new RegisterInfoItem();
            registerInfoItem.setItemId(item[0]);
            registerInfoItem.setRegisterContents(item[1]);

            registerInfoItemList.add(registerInfoItem);
        }

        responseContextXmlEntity.setRegisterInfoItemList(registerInfoItemList);
        getUseInfoLogicResXmlEntity
                .setResponseContextXmlEntity(responseContextXmlEntity);

        return getUseInfoLogicResXmlEntity;
    }

}


<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response>
    <result>
        <code>000</code>
    </result>
    <responseContext>
        <registerInfoItemList>
            <registerInfoItem>
                <itemId>001</itemId>
                <registerContents>20170723080000</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>002</itemId>
                <registerContents>9999</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>003</itemId>
                <registerContents>1234567890123456789</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>004</itemId>
                <registerContents>0001</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>005</itemId>
                <registerContents>1</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>006</itemId>
                <registerContents>00001</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>007</itemId>
                <registerContents>市ヶ谷</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>008</itemId>
                <registerContents>1234567890</registerContents>
            </registerInfoItem>
            <registerInfoItem>
                <itemId>009</itemId>
                <registerContents>9999999999ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ</registerContents>
            </registerInfoItem>
        </registerInfoItemList>
    </responseContext>
</response>
