package jp.co.nttdata.ma.batch.app.sample.retry;

import java.util.HashMap;
import java.util.Map;
import jp.co.nttdata.ma.batch.app.common.logic.ExitStatus;
import jp.co.nttdata.ma.batch.app.common.logic.LogicException;
import jp.co.nttdata.ma.batch.app.common.sftp.SftpClient;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.retry.RetryCallback;
import org.springframework.retry.RetryContext;
import org.springframework.retry.backoff.ExponentialBackOffPolicy;
import org.springframework.retry.policy.SimpleRetryPolicy;
import org.springframework.retry.support.RetryTemplate;

@Slf4j
public class SftpRetryTest {

  @Autowired
  SftpClient sftpClient;

  static public void main(String[] args) throws Throwable {
    SftpRetryTest test = new SftpRetryTest();
    test.testGet();

  }

  private void testGet() throws Throwable {

    RetryTemplate retryTemplate = new RetryTemplate();

    // trueで設定した○○Exceptionが発生した場合、処理を再試行
    Map<Class<? extends Throwable>, Boolean> retryableExceptions = new HashMap<>();
    retryableExceptions.put(RetryableException.class, true);

    // falseで設定した××Exceptionが発生した場合、処理を終了
    retryableExceptions.put(UnretryableException.class, false);

    // 再試行のルールの設定：○○Exceptionが発生した場合、最大試行回数Nを設定
    SimpleRetryPolicy retryPolicy = new SimpleRetryPolicy(5, retryableExceptions);
    retryTemplate.setRetryPolicy(retryPolicy);

    // 再試行間隔の設定： 初期値 (initialInterval) は 500ms に、係数 (Multiplier) は 2 にすることで倍々にしていくことにする
    ExponentialBackOffPolicy exponentialBackOffPolicy = new ExponentialBackOffPolicy();
    exponentialBackOffPolicy.setInitialInterval(500);
    exponentialBackOffPolicy.setMultiplier(2);
    retryTemplate.setBackOffPolicy(exponentialBackOffPolicy);

    try {
      log.info("download file start...");
      int resultSuccess = retryTemplate.execute(new RetryCallback<Integer, Throwable>() {

        @Override
        public Integer doWithRetry(RetryContext context) throws Throwable {
          // SFTPでファイル取得
          try {
            sftpClient.get("/home/appluser/xxx.csv", ".");
          } catch (RuntimeException e) {
            throw new RetryableException();
          }
          return 0;
        }

      });
      log.info("download file success ...");
    } catch (Exception e) {
      log.info("download file fail ...");
      throw new LogicException("i.sample1.0001", ExitStatus.NORMAL, e);
    }

  }

  public class UnretryableException extends Exception {
  }

  public class RetryableException extends Exception {
  }

}
