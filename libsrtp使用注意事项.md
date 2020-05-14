# demo代码(示例不全)
```c++
srtp_policy_t* _srtpRecvPolicy
memset(_srtpRecvPolicy, 0x0, sizeof(srtp_policy_t));
srtp_crypto_policy_set_rtp_default(&_srtpRecvPolicy->rtp);
srtp_crypto_policy_set_rtcp_default(&_srtpRecvPolicy->rtcp);
_srtpRecvPolicy->allow_repeat_tx = 1;
_srtpRecvPolicy->window_size = 1024;


_srtpRecvPolicy.ssrc = {ssrc_any_inbound, 0};
_srtpRecvPolicy.key = (unsigned char*) _remoteKey.masterkey.data();
_srtpRecvPolicy.next = nullptr;

srtp_err_status_t ret = srtp_err_status_fail;
ret = srtp_crypto_policy_set_from_profile_for_rtp(&_srtpRecvPolicy.rtp, (srtp_profile_t) _remoteKey.param.srtpProfile);
if (ret != srtp_err_status_ok) {
     return -1;
}

ret = srtp_crypto_policy_set_from_profile_for_rtcp(&_srtpRecvPolicy.rtcp, (srtp_profile_t) _remoteKey.param.srtpProfile);

if (ret != srtp_err_status_ok) {
     return -1;
}

ret = srtp_create(&_recvSession, &_srtpRecvPolicy);

srtp_unprotect(_recvSession, pData, &len);

```


# 注意事项
- srtp只能加密负载，不加密rtp头，但是会对rtp头进行校验，因此对rtp包进行修改，即使是不参与加密的rtp进行修改也不行
- srtp允许seq乱序，但是有窗口限制，可通过window_size参数设置，默认128，范围[64, 2^15]
- 默认不允许seq重复，设置allow_repeat_tx=1，加密端seq可重复，但解密端仍然不能重复
- 即使收发双方srtp报文完全一致，密钥也能对上，也有可能解密报错，因为srtp对rtp头进行了哈希运算，包括seq的翻转次数。如果收发双方srtp_session记录的翻转次数不一致，哪怕报文及密钥完全一致，也会报错。
