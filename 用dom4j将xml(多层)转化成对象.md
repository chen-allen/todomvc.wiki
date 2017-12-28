xml格式：
<?xml version="1.0"?>
<COMMAND>
<TYPE>C2CTRANSFER</TYPE>
<DATE>2-4-2017 14:43:02</DATE>
<EXTNWCODE>MO</EXTNWCODE>
<MSISDN1>994222</MSISDN1>
<PIN>123</PIN>
<LOGINID>Mo_cce</LOGINID>
<PASSWORD>2468</PASSWORD>
<EXTCODE>123</EXTCODE>
<EXTREFNUM>12345</EXTREFNUM>
<MSISDN2>Ma_c</MSISDN2>
<EXTCODE2>145</EXTCODE2>
<LOGINID2>994222</LOGINID2>
<PRODUCTS>	
    <PRODUCTCODE>5</PRODUCTCODE>
    <QTY>50000</QTY>
 </PRODUCTS>
<LANGUAGE1>0</LANGUAGE1>
</COMMAND>

对象：
public class C2CTransferReq extends BaseReq{
	private String type;
    private String date;
    private String extnwcode;
    private String msisdn1;
    private String pin;
    private String loginid;
    private String password;
    private String extcode;
    private String extrefnum;
    private String msisdn2;
    private String loginid2;
    private String extcode2;
    private Products products;
    private String language1;
}

所有函数：
public static <T> T parseRequest2(Class<C2CTransferReq> class1,Class<Products> class2,Element ele) throws InstantiationException, IllegalAccessException{
        
        Object obj = class1.newInstance();
        Object obj2 = class2.newInstance();
        
	List<Element> nodes = ele.elements();
        
        Field[] fields = class1.getDeclaredFields();
        Field[] fields2 = class2.getDeclaredFields();
        for(Element e:nodes){
        	List<Element> nodes2 = e.elements();
        	if(!nodes2.isEmpty()){
        		for(Element t:nodes2){
        			String pname2 =  t.getName();
                    String value2 = t.getTextTrim();
                    for(Field f:fields2){
                        if(f.getName().equalsIgnoreCase(pname2)){
                            f.setAccessible(true);
                            f.set(obj2, value2);
                            break;
                        }
                    }
        		}
        	}
        	else{
        		String pname =  e.getName();
        		String value = e.getTextTrim();
        		for(Field f:fields){
        			if(f.getName().equalsIgnoreCase(pname)){
        				f.setAccessible(true);
        				f.set(obj, value);
        				break;
        			}
        		}
        	}
        }
        ((C2CTransferReq) obj).setProducts((Products) obj2);
        return (T)obj;
    }
