using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using NetOpenX.Rest;
using NetOpenX.Rest.Client.Model.NetOpenX;
using NetOpenX.Rest.Client;
using NetOpenX.Rest.Client.Model;
using NetOpenX.Rest.Client.BLL;
using NetOpenX.Rest.Client.Model.Custom;
using NetOpenX.Rest.Client.Model.Enums;
using System.Collections.Generic;

namespace UnitTestProject2
{
    [TestClass]
    public class UnitTest2
    {
        [TestMethod]
        public void TestMethod1()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            if (token == null)
            {
                Assert.IsTrue(false);
            }
        }


        [TestMethod]
        public void TestMethod2()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            var _ARPsManager = new ARPsManager(_oAuth2);
            var resultAllCM = _ARPsManager.GetInternal();

            var resultCMById = _ARPsManager.GetInternalById("C0001");

            var resultFilterCM = _ARPsManager.GetInternal(new SelectFilter() {

                Limit = 10,
                Offset = 0,
                Filter = "CARI_KOD like '%CARI%'",
                Fields = new List<string>() {"CARI_KOD", "CARI_ISIM", "Plasiyer_Kodu" }
                ,
                Sort = new List<SortParam>()
                {
                    new SortParam() {Column = "CARI_KOD", SortType = SortParamType.ASC }
                }
            });

            if (resultFilterCM == null)
            {
                Assert.IsTrue(false);
            }

        }

        [TestMethod]
        public void TestMethod3()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            var _ARPsManager = new ARPsManager(_oAuth2);
            var _dummyArps2 = new ARPs()
            {

                CariTemelBilgi = new ARPsPrimInfo()
                {
                    CARI_KOD = "CARI001",
                    CARI_ISIM = "Resta Cari",
                    CARI_TIP = "S",
                    Sube_Kodu = 0,
                    ACIK1 = "acasad1",
                    ACIK2 = "acik2",
                    ACIK3 = "acasd3",
                    CARI_ADRES = "isfdmir",
                    CARI_IL = "ifghmir",
                    CARI_TEL = "232212423566",
                    CARI_ILCE = "kssadak",
                    EMAIL = "netopenx@logo.com.tr",
                    WEB = "www.logo.com.tr",
                    CM_RAP_TARIH = DateTime.Now

                },

                CariEkBilgi = new ARPsSuppInfo()
                {
                    CARI_KOD = "CARI001",
                    TcKimlikNo = "12345678911",
                    Kull1N = 1,
                    Kull1S = "1",
                    S_Yedek1 = "syedek1"
                },

                IsletmelerdeOrtak = true,
                SubelerdeOrtak = true

            };

            _ARPsManager.DeleteInternalById(_dummyArps2.CariTemelBilgi.CARI_KOD);
            var result = _ARPsManager.PostInternal(_dummyArps2);
            var subeOrtak = result.Data.SubelerdeOrtak.GetValueOrDefault();

            if (result.Data==null && subeOrtak == false)
            {
                Assert.IsTrue(false);

            }


        }



        //Kasa Cari Ödeme @@@@@@@@YENİ YAPILANLAR
        [TestMethod]
        public void TestMethod4()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            SafeDepositsManager _maneger2 = new SafeDepositsManager(_oAuth2);

            SafeDeposits kasa = new SafeDeposits();
                
                kasa.KsMas_Kod = "00";  //Kasa Kodu
                kasa.IO = "G";
                kasa.Tip = "C";
                kasa.Kod = "00000001";     //Cari Kodu
                kasa.Fisno = "264";
                kasa.Tutar = 500;
                kasa.Proje_Kodu = "1";
                kasa.Tarih = DateTime.Today;


            var result = _maneger2.PostInternal(kasa);

            if (result.Data == null)
            {
                Assert.IsTrue(false);

            }

        }

        //Kasa Çek Ödeme @@@@@@@@YENİ YAPILANLAR
        [TestMethod]
        public void TestMethod5()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            SafeDepositsManager _manager2 = new SafeDepositsManager(_oAuth2);

            SafeDeposits kasa = new SafeDeposits();

            kasa.KsMas_Kod = "00";              //Kasa Kodu
            kasa.IO = "G";
            kasa.Tip = "C";
            kasa.Tutar = 15;
            kasa.Fisno = "H00000000011299";     //Çek numarasi
            kasa.Cari_Muh = "C";
            kasa.Kod = "1";                 //Veren Cari Kodu
            kasa.Proje_Kodu = "1";
            kasa.Tarih = DateTime.Today;
            

            var result = _manager2.PostInternal(kasa);

            if (result.Data == null)
            {
                Assert.IsTrue(false);

            }
        }


        //Kasa Senet Ödeme @@@@@@@@YENİ YAPILANLAR
        [TestMethod]
        public void TestMethod6()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;
            SafeDepositsManager _manager2 = new SafeDepositsManager(_oAuth2);
            SafeDeposits senet = new SafeDeposits();

            senet.KsMas_Kod = "00";
            senet.IO = "G";
            senet.Tip = "C";
            senet.Tutar = 200;
            senet.Fisno = "A70000000000051";
            senet.Cari_Muh = "C";
            senet.Kod = "1";
            senet.Plasiyer_Kodu = "1";
            senet.Proje_Kodu = "1";
            senet.Tarih = DateTime.Today;

            

            var result = _manager2.PostInternal(senet);

            if (result.Data == null)
            {
                Assert.IsTrue(false);

            }

        }

        //Kasa Transfer @@@@@@@@YENİ YAPILANLAR
        [TestMethod]
        public void TestMethod7()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            SafeDepositsManager _manager2 = new SafeDepositsManager(_oAuth2);

            SafeDeposits kasa = new SafeDeposits();

            kasa.KsMas_Kod = "01";         //Transfer Kasasi (kaynak kasa)
            kasa.Yedek1 = "00";            //Çalisilan Kasa  (hedef kasa) 
            kasa.IO = "C";
            kasa.Tip = "T";
            kasa.Fisno = "9";
            kasa.DovizTut = 300;           //Transfer Kasasi dovizli ise Doviz Tutar miktari girilir
            kasa.Tutar = 450;
            kasa.Plasiyer_Kodu = "1";
            kasa.Proje_Kodu = "1";
            kasa.Tarih = DateTime.Today;


            var result = _manager2.PostInternal(kasa);

            if (result.Data == null)
            {
                Assert.IsTrue(false);

            }
        }

        //Kasa Çoklu Kalem Girişi @@@@@@@@YENİ YAPILANLAR
        [TestMethod]
        public void TestMethod8()
        {
            oAuth2 _oAuth2;
            _oAuth2 = new oAuth2("http://localhost:7070");
            _oAuth2.Login(new JLogin()
            {
                BranchCode = 0,
                NetsisUser = "netsis",
                NetsisPassword = "1234",
                DbType = JNVTTipi.vtMSSQL,
                DbName = "CIGDEM804",
                DbPassword = "",
                DbUser = "TEMELSET"
            });
            string token = _oAuth2.AccessToken;

            SafeDepositsManager _manager2 = new SafeDepositsManager(_oAuth2);

            SafeDeposits kasa = new SafeDeposits();
            JKasaKdv kasaKdv = new JKasaKdv();
            
            kasa.KsMas_Kod = "1"; //Kasa Kodu
            kasa.IO = "G";
            kasa.Tip = "F";
            kasa.Kod = "600-01-001"; //Muhasebe Karsilik Kodu
            kasa.Fisno = "x10";
            kasa.Tarih = DateTime.Today;



            //kasaKdv = kasa.KasaKalemYeni();
            kasaKdv.Kdv_Dahil = true;
            kasaKdv.Kod = "600-01-001";
            kasaKdv.Tutar = 200;
            kasaKdv.KdvMuhKod = "702-01-001";
            kasaKdv.Kdv_Oran = 8;
            kasaKdv.Miktar = 1;


            /*kasaKdv = kasa.KasaKalemYeni();
            kasaKdv.Kdv_Dahil = true;
            kasaKdv.Kod = "600-01-002";
            kasaKdv.Tutar = 400;
            kasaKdv.KdvMuhKod = "191-20-01";
            kasaKdv.Kdv_Oran = 8;
            kasaKdv.Miktar = 1;
            kasaKdv.Aciklama = "ac2";
            */

            var result = _manager2.PostInternal(kasa);

            if (result.Data == null)
            {
                Assert.IsTrue(false);

            }
        }



    }
}