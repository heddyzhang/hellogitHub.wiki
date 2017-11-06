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