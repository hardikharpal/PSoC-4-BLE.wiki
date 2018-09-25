Welcome to the PSoC-4-BLE wiki!
/ Structure Definition for SR-Bridge Process related Timers
typedef struct __attribute__((packed))
{
   uint8_t         ReadIdx;
   uint8_t         WriteIdx;
   uint8_t         TotalCnt;
   tsSR_UartData   RxData[UART_QUEUE_MAX_CNT];
}tsSR_UartRxBuff;
typedef struct __attribute__((packed))
{
   char            Data[UART_RX_BUFFER_SIZE];
   uint16_t        Len;
}tsSR_UartData;
////////////////////////////////////////////////////////////////
cfile 
tsSR_UartRxBuff gtsSR_UartRxBuff = {0};
uart call back
 memcpy(&gtsSR_UartRxBuff.RxData[gtsSR_UartRxBuff.WriteIdx].Data[gtsSR_UartRxBuff.RxData[gtsSR_UartRxBuff.WriteIdx].Len], buffer, size);
           gtsSR_UartRxBuff.RxData[gtsSR_UartRxBuff.WriteIdx].Len += size;
           gtsSR_ProcessTMR.u32_UartGetTimeMs = 0;
           gtsSR_ProcessState.UartTimerStart = 1;
// uart init func
    memset(&gtsSR_UartRxBuff, 0, sizeof(gtsSR_UartRxBuff));
// uart parser
memset(&gtsSR_UartRxBuff.RxData[gtsSR_UartRxBuff.ReadIdx], 0, sizeof(gtsSR_UartRxBuff.RxData[gtsSR_UartRxBuff.ReadIdx]));

   gtsSR_UartRxBuff.ReadIdx++;
   if(UART_QUEUE_MAX_CNT <= gtsSR_UartRxBuff.ReadIdx)
   {
       gtsSR_UartRxBuff.ReadIdx = 0;
   }

   if(gtsSR_UartRxBuff.TotalCnt)
   {
       gtsSR_UartRxBuff.TotalCnt--;
   }
// main while loop
if((gtsSR_ProcessState.UartParseFlag) || (0 != gtsSR_UartRxBuff.TotalCnt))
       {
           SR_UartDataParser();
           gtsSR_ProcessState.UartParseFlag = 0;
       }
//time isr
 if(gtsSR_ProcessState.UartTimerStart)
   {
       gtsSR_ProcessTMR.u32_UartGetTimeMs += SYSTICK_MS;
       if(UART_RX_CHAR_TIME_MS <= gtsSR_ProcessTMR.u32_UartGetTimeMs)
       {
           gtsSR_ProcessState.UartTimerStart = 0;
           gtsSR_ProcessTMR.u32_UartGetTimeMs = 0;
           gtsSR_ProcessState.UartParseFlag = 1;

           gtsSR_UartRxBuff.TotalCnt++;
           if(UART_QUEUE_MAX_CNT <= gtsSR_UartRxBuff.TotalCnt)
           {
               gtsSR_UartRxBuff.TotalCnt = UART_QUEUE_MAX_CNT;
           }
           gtsSR_UartRxBuff.WriteIdx++;
           if(UART_QUEUE_MAX_CNT <= gtsSR_UartRxBuff.WriteIdx)
           {
               gtsSR_UartRxBuff.WriteIdx = 0;
           }
       }
   }