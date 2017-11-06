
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

